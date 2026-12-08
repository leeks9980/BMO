# BMO 개발 기록 — 2026-12-08

범위: UF18 이미지 분석부터 ARMv6 런타임, OTA 서명, HTTPS, DNS 및 DHCP Hook 통합까지. 사용자 터미널 로그에 따른 개발 체크포인트이며 독립 펌웨어 부팅 성공을 의미하지 않는다.

## 1. 펌웨어 및 Ramdisk

- 대상 SHW-M240S, 실기기 TG18 / Android 2.3.4 / Linux 2.6.35.7-perf. 개발 이미지 UF18. 두 빌드의 커널/모듈 및 시스템 라이브러리 호환성을 별도로 확인해야 한다.
- UF18 boot.img(6,406,144 bytes), recovery.img(6,819,840 bytes) 분리 및 Android boot header, zImage, gzip/cpio ramdisk 추출. 두 이미지의 커널 SHA-256 동일.
- 원본 boot_root를 보존하고 bmo_root를 구성. zygote/media/playsound 비활성화, dashboard launcher 등록, ADB 유지, /data/bmo 영속 저장소 및 업데이트 설정 구성.
- BCM4329 dhd.ko, firmware/NVRAM, wpa_supplicant, dhcpcd 기반 네트워크 서비스 초안. UF18 모듈과 TG18 모듈의 vermagic 차이 확인. 아직 독립 Wi-Fi 초기화 및 인증은 검증하지 않았다.
- 원본 Ramdisk 디스크 사용량 7.2 MiB, 현재 개발 Ramdisk 7.6 MiB, BMO 하위 디렉터리 320 KiB. 이는 압축 부팅 이미지 크기가 아니다.

## 2. ARMv6 전용 런타임

| 항목 | 기존 | 신규 |
|---|---|---|
| GCC | 11.4 | 13.2.0 |
| libc | glibc 2.35 | uClibc-ng 1.0.43 |
| Linux headers | 5.15 | 2.6.32.71 |
| runtime_test 크기 | 584656 B | 115820 B |
| QEMU arm1136 | 성공 | 성공 |
| TG18 실기기 | FATAL: kernel too old | BMO ARMv6 runtime OK |

Crosstool-NG 1.26.0, Binutils 2.40, arm1136jf-s, ARM mode, 32bit little endian, EABI soft float, MMU. 기존 glibc의 ABI 최소 커널 3.2.0과 실제 2.6.35.7의 불일치를 해결했다. 기본 malloc/stdio/file I/O 동작을 실기기에서 확인했으며 모든 syscall 호환성이 검증된 것은 아니다. 설정 백업용 로컬 경로 firmware/tools/toolchain/bmo-armv6.config. libtool-bin 누락으로 configure 실패 후 수정.

## 3. OTA 서명 검증

- dashboard 0.1.1 패키지: tar.gz 내부 manifest.json, payload.bin. payload 5868 B, SHA-256 69db886a718dec4492ca3c8936cd9b7438b2fdc84c398feae192fb0b7b3c037f.
- RSA-2048 / SHA-256 PKCS#1 v1.5 서명 256 B, OpenSSL PC 검증 성공 및 변조 차단.
- 기존 Android OpenSSL 1.0.0a 대신 Mbed TLS 3.6.8 정적 ARM 빌드. libmbedcrypto.a 860 KiB, libmbedtls.a 384 KiB, libmbedx509.a 93 KiB.
- bmo-verify 194056 B, QEMU 및 TG18 실기기 모두 정상 패키지 0, 변조 1, 서명 누락 2. Ramdisk 설치 후 QEMU 재검증 성공.
- 설정 정책: GitHub Releases, 21600초 주기 확인, 자동 설치 금지, 배터리 최소 50%, 서명 필수, 다운그레이드 금지, 롤백 목표.
- 아직 설치기, 버전/기기 검사, 안전한 압축 해제, 파일 변경 방지, 신뢰 공개키 경로 고정, 실제 롤백 미구현. 개인키는 공개 저장소에 포함하지 않는다.

## 4. HTTPS 실험

bmo-https 정적 실행 파일 501308 B, CA bundle 167431 B. QEMU에서 example.com 및 GitHub API HTTP 200, TLS 1.3, CHACHA20-POLY1305-SHA256, 인증서 검증 성공.

실기기 Android Wi-Fi에서 ICMP 및 Android DNS 성공. 초기 시스템 시간이 2007년으로 설정되어 수동으로 현재 시각 수정. 첫 TLS 시도는 난수 초기화에서 60초 시간 초과. /dev/random 비차단 64 B 요청에 16 B 반환, /dev/urandom은 64 B 반환. entropy_avail 131에서 7 bits로 감소. Mbed TLS 기본 /dev/random 대기가 원인으로 강하게 지목됐다.

테스트 전용 bmo-https-test에서 mbedtls_platform_dev_random을 /dev/urandom으로 변경 후 난수 및 CA 로드 성공. uClibc DNS 조회는 /etc/resolv.conf 부재 상태에서 실패. bmo-https-ip로 TCP 대상 IP와 TLS 호스트명/SNI를 분리하고 Android ping에서 얻은 IP를 전달했다. 처음 IP 추출 정규식이 84를 반환하는 오류를 수정한 후 성공.

**실기기 최종 로그 요약:**
```text
TCP connection OK
TLS handshake OK
Certificate verified
TLS version: TLSv1.3
Cipher: TLS1-3-CHACHA20-POLY1305-SHA256
HTTP/1.1 200 OK
Content-Length: 4796
Received: 6142 bytes
EXIT_CODE:0
```

공개 GitHub 저장소 API 응답 수신 성공. Android가 Wi-Fi 및 주소 조회를 담당한 상태이며 독립 DNS, 부팅 초기 난수 안전성, 자동 시간 동기화는 미검증. HTTPS 테스트용 바이너리는 Ramdisk에 아직 통합하지 않았다. 실제 API 키/개인정보 통신에 사용하지 않는다. HTTP 상태/길이 검증, 리다이렉트, 다운로드 제한 및 원자적 저장도 추가 구현 필요.

## 5. DNS 및 DHCP

- Ramdisk /etc/resolv.conf 생성. DNS 주소 고정하지 않음.
- bmo-dns.sh: Ubuntu에서 PATH 때문에 grep 실패 후 수정. PC 테스트 통과했으나 실기기 구형 셸에서 [: permission denied 발생.
- bmo-dns.c: inet_pton, mkstemp, fflush/fsync, rename 사용. 정상 IPv4, 비정상 주소 6종, 기존 파일 보존 QEMU 통과. 실제 DHCP 속성의 DNS를 임시 파일에 기록하는 실기기 시험 성공. _GNU_SOURCE 및 -Werror=implicit-function-declaration로 함수 선언 경고 제거 후 QEMU 재검증 및 Ramdisk 교체. 수정 후 바이너리 실기기 재시험은 아직 하지 않음.
- TG18 DHCP 속성 result=ok, reason=BOUND, dns1 및 IP/게이트웨이/임대 시간 확인. dhcpcd의 -c script 옵션 확인. 기존 01-test, 20-dns.conf, 95-configured, dhcpcd-run-hooks, dhcpcd.conf 5개 파일을 로컬 백업.
- DHCP Hook은 interface, reason, new_domain_name_servers 환경변수 사용. BOUND/RENEW 모의 DNS 생성/갱신, 잘못된 DNS 차단, RELEASE 초기화 테스트 모두 성공.
- bmo-dhcp-run은 기존 Samsung Hook과 BMO Hook을 순서대로 실행하도록 구성. 문법 검사 및 Ramdisk 설치 성공.
- 최신 init.rc 등록:
```text
service bmo_dhcp /system/bin/dhcpcd -c /bmo/bin/bmo-dhcp-run eth0
    user root
    disabled
    oneshot
```
자동 시작하지 않는다. 실제 DHCP 이벤트 전달, 기존 Hook 권한 및 환경변수 전달, 원자적 DNS 초기화, DNS 설정 쓰기 권한, 독립 도메인 조회 모두 미검증. 빈 resolv.conf만으로 DNS 질의 차단을 보장하지 않으므로 별도 네트워크 준비 상태가 필요하다.

## 6. 현재 Ramdisk 구성

| 경로 ( /bmo/bin/ 아래 ) | 크기 (ls 기준) |
|---|---:|
| bmo-dhcp-hook | 1.3 KiB |
| bmo-dhcp-run | 555 B |
| bmo-dns | 62 KiB |
| bmo-launch | 1.4 KiB |
| bmo-network | 1.2 KiB |
| bmo-verify | 190 KiB |
| dashboard | 5.8 KiB |

/bmo/etc/update/config.json 및 public.pem, /etc/resolv.conf 포함. init.rc.before-dhcp 백업은 최종 이미지 밖으로 이동 필요. 터미널 출력의 줄 표시가 일부 깨져 있어 실제 파일 바이트는 별도 확인 필요.

## 7. 다음 작업 및 안전 게이트

1. Wi-Fi 인증 완료 감지, DHCP 시작/중지, 재연결 및 네트워크 준비 상태 관리. 기존 Android 서비스와 충돌 방지.
2. 실제 DHCP Hook 및 독립 DNS 조회 시험. TG18/UF18 의존성 확인.
3. 안전한 엔트로피 초기화 및 시간 동기화, HTTPS 인증서 검증 유지. HTTP 다운로드 및 OTA 설치/롤백.
4. 실제 AI 데이터 연동, UI/설정/전원 관리.
5. 부팅 이미지 재조립 도구와 원본 byte-identical round-trip 검증, 이미지 크기/헤더/트레일러 확인.
6. 다운로드 모드 USB Code 10 해결, 정확한 파티션 확인, TG18 전체 백업 및 복구 경로 검증 전에는 플래싱 금지.
7. 로컬 소스, 컴파일러 설정, Ramdisk 권한 보존 아카이브, 암호화된 개인키 백업 후에만 WSL/임시 개발환경 삭제.

현재 실기기는 순정 TG18 상태. NAND/bootloader 변경 없음. 이 기록은 사용자 제공 로그 기반이며 로컬 PC 파일을 직접 읽거나 업로드하지 않았다. 독점 펌웨어/드라이버, 개인키, 기기 식별번호, 내부 네트워크 주소 및 토큰은 공개 문서에서 제외한다.


---

## 후속 체크포인트

이 문서는 DHCP 통합 당시의 기록을 보존한다. 이후 V6–V11 개발, OTA 및 실기기 검증 결과와 현재 제한 사항은 [최신 통합 개발 기록](development-v6-v11-2026-12-08.md) 및 [최신 체크포인트](checkpoint.md)를 참조한다. 이 문서의 당시 미구현 항목 일부는 후속 개발에서 소프트웨어 검증을 완료했다.
