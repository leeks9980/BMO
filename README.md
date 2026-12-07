# BMO — Galaxy Ace AI Status Monitor

> 오래된 스마트폰을 PC에 종속되지 않는 독립형 AI 모니터링 IoT 기기로 재활용한다.

2011년 삼성 Galaxy Ace 국내판 SHW-M240S의 Linux 커널과 하드웨어 드라이버를 활용하고, Android 사용자 공간을 BMO 전용 최소 Linux 환경으로 교체하는 프로젝트다.

![BMO 대시보드 설계 예시](docs/assets/bmo-dashboard.svg)

*480 × 320 가로 화면 설계 예시. 수치는 가상 데이터이며 최종 디자인은 변경될 수 있다.*

## 개발 현황 — 2026-12-08 (DHCP 통합 체크포인트)

- ARMv6 framebuffer, 터치 스크롤, Recovery 환경 실행 확인.
- UF18 boot/recovery 분해 및 BMO Ramdisk 초안 제작. 현재 실기기는 TG18, 커널/모듈 호환성 및 실제 복구는 미검증.
- GCC 13.2.0 / uClibc-ng 1.0.43 / Linux headers 2.6.32.71 전용 컴파일러 구축 및 실기기 기본 런타임 성공.
- Mbed TLS 3.6.8 정적 빌드, RSA-2048/SHA-256 OTA 서명 검증 및 변조 차단 실기기 성공.
- Android Wi-Fi 및 IP 직접 전달 환경에서 TLS 1.3 / GitHub API HTTP 200 성공. 안전한 초기 난수 및 독립 DNS는 미해결.
- 네이티브 DNS 파일 생성 실기기 성공, DHCP Hook 모의 테스트 성공, Ramdisk 및 init.rc 등록 완료. 자동 시작 및 실제 DHCP 연동은 미검증.
- 개발 Ramdisk 디스크 사용량 7.6 MiB, BMO 하위 320 KiB. 부팅 이미지 재조립 및 실제 설치 미수행.
- 다운로드 모드 USB Code 10, root 및 전체 NAND 백업, 실제 AI 데이터 연결과 독립 Wi-Fi는 미해결.

**상세 기록:** [2026-12-08 펌웨어·런타임·OTA·HTTPS·DHCP 실험](docs/development-2026-12-08.md)

### 기존 실험 자료

- [실험 기록 및 재현 명령](docs/experiments.md)
- [NAND 및 커널 분석](docs/hardware.md)
- [이전 진행 체크리스트](docs/checkpoint.md)
- [사용자 제공 원본 로그](logs/)

## BMO Firmware v1.0 — 승인된 설계 방향

| 항목 | 목표 |
|---|---|
| 하드웨어 | SHW-M240S / ARMv6 / RAM 약 276 MiB |
| 운영체제 | 최소 Linux, 기존 삼성 Linux 2.6.35.7 커널 활용 우선 |
| 화면 | 480 × 320 landscape, framebuffer 직접 제어 |
| 입력 | 터치스크린, 물리 버튼 |
| 통신 | Wi-Fi, USB 개발 및 비상 관리 |
| 업데이트 | Wi-Fi OTA 및 USB 수동 업데이트 |
| 독립성 | PC 연결 없이 부팅, 설정, 표시, 업데이트 가능 |

### 시스템 아키텍처

```mermaid
flowchart TD
    subgraph APPS["BMO OS — Applications"]
        UI["Dashboard / Settings"]
        AI["AI Monitor"]
        SYS["System Monitor"]
    end
    subgraph SERVICES["System Services"]
        NET["Network Manager"]
        UPD["Update Manager"]
        DISP["Display / Input Manager"]
        PWR["Power Manager"]
        STO["Storage / Watchdog / Logs"]
    end
    APPS --> SERVICES
    SERVICES --> INIT["BMO Init / Service Manager"]
    INIT --> K["Existing Linux Kernel"]
    K --> DR["LCD / Touch / Wi-Fi / USB / NAND / Power"]
    DR --> HW["SHW-M240S Hardware"]
    BOOT["Existing Samsung Bootloader"] --> K
```

부트로더 및 커널 변경을 최소화하고 애플리케이션과 서비스 영역을 독립 업데이트 가능하도록 분리한다.

### 독립 네트워크 구성

```mermaid
flowchart TD
    PC["PC — Codex / resource collector"] --> AG["Host Agent"]
    AG --> N["Wi-Fi / Internet"]
    CL["Cloud — supported APIs / update server"] --> N
    SR["Remote Linux server"] --> N
    N --> B["BMO — standalone device"]
    B --> C["Local cache / Dashboard / Settings"]
    USB["USB — development / emergency recovery"] -.-> B
```

PC는 필수 게이트웨이가 아니다. PC에서 실행 중인 작업을 관찰할 때만 해당 PC의 데이터 공급이 필요하다. 가능한 데이터는 BMO에서 직접 수집하며, 연결이 끊기면 마지막 수신 데이터와 갱신 시점을 표시한다.

## 기능 명세

| 영역 | 목표 기능 |
|---|---|
| 시스템 | 자동 부팅, 서비스 시작·종료·재시작, watchdog, 로그, 설정 영속화, NTP, 파일 관리, 안전 모드, 초기화, 인증된 원격 터미널 |
| Wi-Fi | AP 검색, SSID 선택, 가상 키보드, WPA/WPA2 목표, 자동 연결·재연결, DHCP/고정 IP, 신호 강도 및 IP 표시 |
| 통신 | PC 자동 탐색, 다중 PC·서버 연결, 인증된 데이터 수신, 오프라인 캐시, USB 비상 통신 |
| UI | 홈, 기기 목록, 시스템, 설정, Wi-Fi, 업데이트, 복구 화면; 터치 스크롤, 버튼, 팝업, 한글·영문 표시, 테마 |
| AI | Codex 5시간/주간 잔여량 및 초기화 시간, 작업·프로젝트·진행/대기/완료/오류 상태, 확인 가능한 ChatGPT 사용량 및 작업 상태 |
| 모니터링 | PC CPU/GPU/RAM, 원격 서버 자원, 마지막 갱신 시간, 작업 완료 알림, 사용량 그래프, 작업 기록 |
| 전원 | 배터리 잔량·충전·온도, 밝기, 절전, 상시 표시, 터치 깨우기, 물리 버튼, 저전력·과열 보호, 정상 종료·재부팅 |
| 확장 후보 | 웹 관리 페이지, 인증된 원격 명령, Bluetooth, 음성, 카메라, 캐릭터 애니메이션 |

AI 서비스의 데이터 접근 가능 범위는 별도 검증한다. 미지원 데이터는 추정하지 않고 UNKNOWN 또는 미연결 상태로 표시한다. BCM4329 드라이버의 독립 실행과 최신 TLS 라이브러리 호환성도 검증 대상이다. 오래된 커널의 보안 제약을 고려하여 인터넷에 관리 포트를 직접 공개하지 않는다.

## 업데이트 설계

```mermaid
flowchart TD
    A["Wi-Fi OTA / USB package"] --> B["Version / model / compatibility check"]
    B --> C["Signature and SHA-256 verification"]
    C --> D["Battery / free space check"]
    D --> E["Stage package and backup previous version"]
    E --> F["Apply and restart"]
    F --> G{"Health check"}
    G -->|Pass| H["Commit version"]
    G -->|Fail| I["Rollback / recovery"]
```

| 수준 | 업데이트 대상 | 적용 계획 |
|---|---|---|
| Level 1 | Dashboard, AI 모니터, UI, 신규 기능 | 개별 프로그램 교체 및 재시작 |
| Level 2 | 네트워크, 시스템 서비스, 라이브러리 | 검증 후 시스템 재부팅 |
| Level 3 | Kernel, ramdisk, boot image | 별도 복구 환경에서 검증·적용 |

버전 확인, 변경 사항, 진행률, 전자서명, SHA-256, 배터리 및 저장 공간 검증, 이전 버전 복원 기능을 포함한다. 저장 공간 제약으로 애플리케이션 단위의 경량 롤백을 우선하며, 부팅 이미지의 안전한 복구는 별도로 검증한다. 전원 중단 시에도 복구 가능한 적용 절차를 설계한다.

## 프로젝트 디렉터리 계획

```text
BMO/
├── firmware/       # kernel, ramdisk, init, recovery
├── drivers/        # display, touchscreen, wifi, power
├── services/       # network, updater, watchdog, storage, system
├── applications/   # dashboard, settings, monitor
├── assets/         # fonts, icons, themes
├── host_agent/     # codex, chatgpt, pc_monitor, server_monitor
├── config/
├── tools/
├── tests/
├── docs/
└── build/
```

위 구조는 목표 구조이며 실제 디렉터리 및 구현 완료 여부를 의미하지 않는다.

## 구현 로드맵

- [x] ADB 연결 및 하드웨어·커널·파티션 분석
- [x] framebuffer 읽기·쓰기 및 색상 검증
- [x] ARMv6 크로스 컴파일 및 독립 실행
- [x] USB 실시간 테스트 데이터 갱신
- [x] 가로 화면 및 터치 스크롤 프로토타입
- [x] Recovery 환경에서 Framework 없는 실행
- [x] SHW-M240S용 UF18 복구 이미지 확보
- [x] UF18 boot/recovery 구조 분석 및 Ramdisk 추출
- [ ] TG18/UF18 호환성 확인
- [x] uClibc-ng ARMv6 런타임 실기기 검증
- [x] Mbed TLS 및 RSA 서명 검증 실기기 시험
- [x] TLS 1.3 GitHub API 실기기 시험 (Android Wi-Fi / IP 직접 전달)
- [x] 네이티브 DNS 생성 및 DHCP Hook 모의 시험 / Ramdisk 통합
- [ ] DHCP 실제 이벤트, 인증 완료 감지, 독립 DNS 및 안전한 난수/시간 초기화
- [ ] BMO Init, 서비스 관리자, 최소 Linux 환경 제작
- [ ] Wi-Fi 독립 구동 및 네트워크 인증
- [ ] UI, 시스템 설정 및 전원 관리 구현
- [ ] OTA·USB 업데이트 및 롤백 구현
- [ ] 다운로드 모드 USB 연결 문제 해결 및 복구 경로 검증
- [ ] 기존 TG18 전체 파티션 백업 방법 확보
- [ ] BMO 전용 부팅 이미지 제작 및 안전한 설치
- [ ] 실제 AI 데이터 연동 및 통합 테스트
- [ ] 소스와 결과물 백업, WSL Ubuntu / usbipd-win / VirtualBox 임시 개발 환경 정리

## 안전 및 배포

국내판 SHW-M240S 전용이다. 해외 GT-S5830 펌웨어와 호환된다고 가정하지 않는다. UF18 확보는 실제 복구 성공을 의미하지 않는다. 검증된 복구 전송 경로와 백업을 확보하기 전에는 NAND 또는 부트로더에 쓰지 않는다. 충전 및 배터리 보호 기능을 유지한다.

순정 펌웨어, 독점 드라이버 바이너리, 기기 식별정보, 인증 토큰, Wi-Fi 비밀번호는 공개 저장소에 추가하지 않는다. 실제 개발 소스와 기기 바이너리는 현재 사용자 PC에 보관되어 있으며 이 문서는 설계 명세다.
