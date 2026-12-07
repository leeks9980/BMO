# BMO — Galaxy Ace AI Status Monitor

2011년 삼성 Galaxy Ace 국내판 SHW-M240S를 Codex/ChatGPT 상태 표시 전용 기기로 재활용하는 프로젝트. 최종 목표는 순정 Linux 커널과 필요한 드라이버를 유지하고 Android 사용자 공간을 최소 Linux 환경으로 교체하는 것이다.

## 체크포인트 — 2026-12-07

22개 주요 단계 중 12개 완료(약 55%, 단계 수 기준). ARMv6 독립 실행 프로그램, LCD 직접 출력, USB 실시간 수치 갱신까지 검증했다. 현재 다운로드 모드 USB Code 10 문제로 복구 수단 확보가 보류 중이다. 아직 펌웨어를 수정하지 않았다.

- [실험 기록 및 재현 명령](docs/experiments.md)
- [NAND 및 커널 분석](docs/hardware.md)
- [진행 체크리스트](docs/checkpoint.md)
- [사용자 제공 원본 로그 (식별정보 일부 마스킹)](logs/)

## 목표 구조

PC의 AI 상태 수집 → Wi-Fi → ARMv6 네이티브 렌더러 → framebuffer → 480×320 가로 LCD. 현재는 USB 및 320×480 세로 테스트만 완료. 실제 AI 사용량 데이터 연동은 미구현.

## 주의

국내판 SHW-M240S 전용 프로젝트다. 해외 GT-S5830 펌웨어와 호환된다고 가정하지 않는다. 순정 복구 이미지 및 전송 경로 확보 전 NAND 쓰기 금지. 실제 소스 및 기기에서 추출한 바이너리는 사용자 PC에 있으며 이 체크포인트에는 포함하지 않았다.
