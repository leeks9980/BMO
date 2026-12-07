# 실험 기록

## E01 — ADB 연결
Windows 11에서 삼성 ADB 드라이버(5.30.14.0, ssadadb2.inf)는 인식했으나 최신 ADB는 기기를 찾지 못했다. ADB_LIBUSB=0도 실패. platform-tools 28.0.3에서 `adb devices -l` 성공. 일반 모드 PID 689E.

## E02 — 프레임버퍼 읽기 및 출력
`/dev/graphics/fb0`, 320×480, 32bpp, stride 1280, virtual_size 320,960. shell은 graphics 그룹에 속해 root 없이 접근 가능. 두 프레임 총 1,228,800바이트.

```powershell
.\adb.exe shell dd if=/dev/graphics/fb0 of=/data/local/tmp/fb.raw bs=1024 count=1200
.\adb.exe shell chmod 644 /data/local/tmp/fb.raw
.\adb.exe pull /data/local/tmp/fb.raw
```
`exec-out`은 구형 기기에서 실패. RGB 테스트 파일을 push하고 dd로 출력했으며 사용자 확인: 빨강, 초록, 파랑 정상 표시. 두 프레임 쓰기 약 0.042~0.043초(실제 화면 FPS는 아님). 기존 fb.raw로 복원 성공.

## E03 — ARMv6 독립 실행
WSL Ubuntu 22.04 설치, gcc-arm-linux-gnueabi 11.4.0 사용. Windows 공유 폴더 `C:\Users\<USER>\galaxy_ace_project`에 작업 파일 보존.

```bash
arm-linux-gnueabi-gcc -march=armv6 -marm -mfloat-abi=soft -nostdlib -static -ffreestanding -fno-builtin -fno-pie -no-pie -fno-stack-protector -O2 -Wl,-e,_start dashboard.c -o dashboard_arm
```
hello_arm: ELF32 ARM EABI5, static, 1160 bytes. 기기에서 `Hello Galaxy Ace!` 출력 성공. libc 없이 ARM syscall 사용.

## E04 — 네이티브 LCD 및 대시보드
lcd_test.c: 직접 픽셀/사각형 그리기, 두 버퍼 복제, 부분 쓰기 처리. 사용자 확인 정상 출력.
dashboard.c: 5×7 글꼴, 5시간/주간 잔여량, 진행 막대, 현재 작업, USB 상태. 78/62에서 35/91로 변경 후 재컴파일 및 push 성공. 사용자: “변경은 됬어”. 최종 가로 화면과 Wi-Fi는 후순위로 결정.

## E05 — 실시간 USB 입력
 dashboard_live.c: stdin에서 두 정수(0~100) 파싱, 화면 갱신, UPDATE OK 응답, q 종료. `adb shell`에서 실행 후 35 91 등의 입력 테스트. 사용자: “정상적으로 작동하는거 확인 했어”. 실제 Codex/ChatGPT API 연결은 아직 없음.

## E06 — 권한 및 복구 모드
일반 모드 shell uid2000, ro.secure=1, ro.debuggable=0, su 미확보. adb root 후에도 uid2000. 복구 모드 진입 성공, Android framework 없이 init/recovery/adbd 실행. rootfs와 system은 rw이나 shell 권한은 그대로. adb root 후 연결 끊김, ADB 서버 재시작/재연결로 복구. recovery.log, /recovery 파일, default.prop, ueventd.rc, recovery.fstab, config.gz 확보. /recovery 파일은 전체 복구 파티션 이미지가 아님. test-keys 표기는 업데이트 서명 허용 증거가 아님.

## E07 — 커널 및 NAND 정보
bmlinfo에서 15개 파티션 주소/크기 및 6개 bad-unit 매핑 확보. stlinfo 출력 없음. 커널 설정 압축 해제 성공(사용자 Ubuntu 터미널 출력 확인). 자세한 내용은 hardware.md 및 logs 참고.

## E08 — 다운로드 모드 및 USB 장애
`adb reboot download` 성공, 사용자: “다운로드 화면이 나왔어 그리고 연결이 끈어 쪗어”. ADB 단절은 정상이나 Windows 다운로드 장치 시작 실패.

- VID 04E8 PID 6601, 삼성 Composite, sscdbus, oem75.inf, 5.30.14.0 (2012-11-30).
- Code 10, ProblemStatus 3221225486 = 0xC000000E.
- USB 포트 변경, pnputil /restart-device 실패. 사용자가 동일 Error 확인.
- oem75.inf 및 oem99.inf 백업 성공.
- pnputil /enum-devices ... /drivers: 삼성 드라이버 및 usbser.inf (CDC class 02/subclass 02) 후보 확인.
- 장치 관리자에서 첫 번째 USB 직렬 장치 선택. COM5 할당됐으나 Error. 서비스 usbser, Code 10, 동일 0xC000000E 확인.
- 원인 미확정. 완전 전원 재시작은 제안됐으나 결과 미확인. WinUSB/libusb 및 Heimdall은 미검증이며 SHW-M240S 호환성 불명.

다운로드 모드의 목적은 개조 전 순정 복구 경로 검증이다. 현재 진입만 검증됐고 복구 능력은 확보되지 않았다. 펌웨어 쓰기는 하지 않았다.
