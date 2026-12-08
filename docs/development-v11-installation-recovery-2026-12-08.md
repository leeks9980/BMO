# V11 용량 최적화, 설치 경로 조사 및 Recovery 통합 시험 (2026-12-08)

이전 기록: [V6–V11 개발](development-v6-v11-2026-12-08.md). 이 문서는 이후 실험의 추가 기록이다. 사용자 터미널 결과와 이전 개발 기록에 근거하며 실제 기기 설치 완료를 의미하지 않는다.

## 1. V11 Split / System / Bootstrap / Package

| 단계 | 결과 |
|---|---|
| Factory | 8,396,800 B, 8 MiB 초과 8,192 B |
| Split | 6,639,616 B, 기존 대비 1,757,184 B 절감 |
| System | UF18 system.rfs 읽기 분석, RFS 이미지 생성/수정 없음 |
| Bootstrap | 6,844,416 B, 46개 파일 설치 번들 3,850,054 B |
| Package | 이미지 재구성, 원본 및 46개 파일, 복사본과 SHA256SUMS 검사 PASS |

Split은 UF18 커널을 보존하고 /system/bmo에 별도 페이로드를 배치하는 설계다. ARM 정적 검증기 QEMU 9/9 (정상, 변조, 권한, 누락, 링크, 추가 파일, 디렉터리 권한/링크, 복원).
System 분석: system.rfs 209,707,008 B, FAT 사본 불일치, 추정 여유 10,231,808 B, 확장 항목 991개, ELF 379개 파일명 기준 직접 의존성 미해결 0. 이는 완전한 런타임 호환성 검증이 아니다. WSL은 RFS를 지원하지 않으며 기존 ARM RFS 모듈은 x86_64 WSL에서 사용할 수 없다.
Bootstrap은 기기 자체 RFS 드라이버를 사용하는 설계이며 UF18 build.prop 검증 및 명시적 설치 승인, 스테이징, 읽기 전용 복원을 전제로 한다. ARM 설치기 QEMU 9/9 (정상, 변조, 잘림, 크기 초과, 기존 설치, 잔여 스테이지, 스테이지 링크, 번들 링크, 안전하지 않은 루트 권한).
Android 시스템 파일 삭제는 수행하지 않았다.

로컬 산출물 (firmware/build 기준):
- v11-split/20261208-201458-615497
- v11-system/20261208-202338-444721
- v11-bootstrap/20261208-202903-461049
- v11-package/20261208-203341-617340

Bootstrap boot SHA256: e9474b3857c501fc25fec948b9cf428c491aff00c2287e727d83e41690457c12
Bundle SHA256: 1dd89b825d5dddde0579123d69cad4c2a00a78c4448b7fd51fcced36fb25ea16

최종 패키지는 candidate-NOT-FOR-FLASH와 stock-recovery-reference로 분리했다. 설치 요청 미포함, 플래시 미승인, 실제 부팅/RFS 쓰기/복구 전송 미검증. 크기 최적화 성공과 설치 가능 여부는 별개다.

## 2. 설치 경로 및 제약

현재 PC 한 대, SD카드/USB 저장장치 없음. 다운로드 모드는 Windows Code 10으로 연결 불가; 정상 Android와 Recovery ADB는 이전에 접근 성공.
- TG18 Recovery bml9 원본 8,388,608 B 확보. bml8은 권한 부족으로 0 B 백업 실패. Boot 파티션 매핑 확정 아님.
- TG18과 UF18 커널 해시가 서로 다르므로 무조건 교차 적용하지 않는다.
- Recovery는 shell UID 2000, ADB root 불가. Cache 업데이트 경로 관련 문자열 존재하나 접근 권한 부족.
- Recovery의 AOSP testkey 일치 확인은 로컬 ZIP 설치 성공을 의미하지 않는다. 실제 설치 시험 없음. ADB sideload 지원 근거 없음.
- zergRush 소스 검토만 수행. 호환성과 복구 가능성 미확인으로 실행하지 않음.
- 삼성 FOTA: com.wssyncmldm, syncmldm.apk/odex, wssyncmlnps.apk/odex 추출 성공. 크기는 각각 77,913 / 985,720 / 9,290 / 322,056 B. ODEX 문자열에서 JNIFOTA, /data/fota/delta.zImage, delta.platform, delta.modem, delta.Sbl 및 backup.platform 확인. 삼성 전용 Delta 업데이트로 추정되며 로컬 사용자 이미지 설치 지원이나 검증 형식은 확인되지 않았다. 설치 시도 없음.

검증된 설치 경로가 아직 없다. 실패한 다운로드 모드/SD카드 경로를 반복하지 않으며 순정 NAND 쓰기는 하지 않는다.

## 3. 화면 출력 문제 및 개발 순서

정상 Android에서 framebuffer에 직접 그리면 SurfaceFlinger 등의 기존 UI 갱신(터치, 상태 표시줄 시간, 알림 등)에 의해 덮어써질 수 있다. Recovery의 V10 실기기 화면/터치 13/13은 기존 검증 결과이며 정상 Android 상시 화면 유지나 독립 부팅 성공이 아니다.
Android APK로의 방향 전환은 철회했다. 사용자의 우선순위는 휴대폰 자체의 화면과 기능 완성 후 PC Agent 개발이다. V12 PC Agent 1차 초안은 제안되었으나 개발 순서에 맞지 않아 보류했다. 실제 Windows/계정/휴대폰 연동 검증 완료로 기록하지 않는다.

## 4. Recovery 통합 시험 (최신)

목표: 기존 V11을 수정하지 않고 임시 Recovery 영역에서 실제 배터리, 기기 정보, Dashboard 및 IPC 통합을 검증한다.

- bmo-control-service와 bmo-control-client를 ARMv6 정적 링크로 빌드 성공. 사용자 file 출력에서 ELF 32-bit ARM EABI5 static 확인.
- 시험 빌드 옵션: SERVER_UID, ALLOWED_UID, ALLOWED_GID, CONFIG_UID, EXPECTED_SERVER_UID를 2000으로 지정하고 서비스 경로는 /tmp/bmo-test 하위로 설정. 모든 초기화 및 소켓 권한 호환성은 아직 미검증.
- 첫 배치 스크립트는 set -e로 터미널 종료. 후속 확인에서 서비스 파일과 IPC 디렉터리 없음, 실행 코드 127. 서비스 자체 실행 실패로 단정할 수 없음.
- 두 번째 배치에서는 배터리 소스 빌드 성공, 기기 정보 소스는 잘못된 V7 백업에서 선택되어 재빌드 필요. /tmp/bmo-test 및 하위 디렉터리 생성 실패, adb push 실패, 로컬 종료 코드 1. 당시 정확한 모드 및 mkdir 실패 이유 미확정.
- 다음 명령은 Recovery /tmp tmpfs 확인, services 폴더 최신 소스만 빌드, /tmp 직접 배치, 실제 센서 데이터 수집 및 mkdir 오류 출력으로 수정 제안. 사용자 실행 결과는 아직 없음.
- Control Service 및 Dashboard IPC 경로를 일치시켜야 하므로 서비스 실행은 보류. 최종 펌웨어의 root 보안 정책을 완화하지 않는다.

## 5. 다음 검증 순서

1. Recovery 임시 배치 및 실제 배터리/기기 정보 수집.
2. Control Service 및 Dashboard의 IPC 통합, 설정/기록 시험.
3. 독립 설치/부팅 경로 해결 및 실제 휴대폰 기능 검증: 화면/터치, Wi-Fi, 전원/밝기, 영속 설정 및 기록, OTA/롤백, 재부팅 및 장기 안정성.
4. 위 휴대폰 기능 검증 이후 PC Agent 재개.

현재 소프트웨어 시험 결과와 실기기 검증을 구분한다. 원본 펌웨어, 바이너리, 개인 계정 정보, 인증키, 로컬 전체 소스는 이 문서에 포함하지 않는다.
