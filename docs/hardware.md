# 하드웨어 및 커널

SHW-M240S, Android 2.3.4 API10, GINGERBREAD.TG18, Linux 2.6.35.7-perf, ARMv6 CPU part 0xb36 (ARM1136 계열), VFP, armeabi, RAM 282884 KiB. LCD 320×480 RGBA8888. 순정 커널 설정 생성일 2011-07-18.

## NAND FSR 1.2.1p1

| BML | 시작 | 끝(미포함) | MiB | ID | 용도 |
|---|---|---|---:|---:|---|
|1|00000000|00180000|1.5|1|미확인|
|2|00180000|00200000|0.5|2|미확인|
|3|00200000|002c0000|0.75|3|미확인|
|4|002c0000|01bc0000|25|4|미확인|
|5|01bc0000|024c0000|9|23|미확인|
|6|024c0000|029c0000|5|25|미확인|
|7|029c0000|02bc0000|2|5|미확인|
|8|02bc0000|033c0000|8|6|커널 후보, 미검증|
|9|033c0000|03bc0000|8|7|복구 후보, 미검증|
|10|03bc0000|03c80000|0.75|8|미확인|
|11|03c80000|04280000|6|9|미확인|
|12|04280000|11bc0000|217.25|21|system 대응|
|13|11bc0000|1d200000|182.25|22|data 대응|
|14|1d200000|1ef00000|29|24|cache 대응|
|15|1ef00000|1f500000|6|26|secure 대응|

주소는 16진수. 총 501 MiB, unit 256 KiB. 불량 블록 6개 예비 블록 매핑. 실제 부팅 파티션 미확정. BML/STL 접근 root 필요.

## 커널 기능
INITRD, MODULES, FB_MSM, S6D16A0X_HVGA, USB_ANDROID_ADB/ACM/RNDIS, EXT2, TMPFS, SDIO 지원. BROADCOM_WIFI=m, RFS/FSR 모듈 방식. 설정 지원은 실제 독립 환경 작동 보장이 아님.

/lib/modules: sec_param.ko, rfs_glue.ko, rfs_fat.ko, fsr_stl.ko, fsr.ko, dhd.ko, bthid.ko.
/system/lib/modules: librasdioif.ko, libra.ko.
/system/etc/wifi: bcm4329_sta.bin, bcm4329_aps.bin, bcm4329_mfg.bin, nvram_net.txt, nvram_mfg.txt, wpa_supplicant.conf, default_ap.conf.
/system/etc/firmware: yamato_pfp.fw, yamato_pm4.fw, wlan 디렉터리.
파일 위치 확인 완료, 실제 모듈 및 펌웨어 파일 백업은 미완료.
