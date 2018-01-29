# Virtual Box란?
가상머신이다.

# Guest Arch Linux
UEFI 모드로 설치하기 위해 설정에서 EFI를 활성화 시킨 후 설치를 진행한다.    
- ##### (EFI를 사용했을 때)UEFI Shell이 나타나면서 부팅이 안되는 경우 [해결방법](https://bbs.archlinux.org/viewtopic.php?id=158003)
```
$ mv /boot/EFI/grub /boot/EFI/BOOT
$ mv /boot/EFI/BOOT/grub_x64.efi /boot/EFI/BOOT/bootx64.efi
```

# Host Arch Linux
## 호스트 모듈 설치
```
$ pacman -S virtualbox-host-modules-arch
```
## 모듈 로드
```
$ modprobe vboxdrv
```
※ 에러가 난다면 커널과 모듈의 버전이 일치하는지 확인한다.
## 머신 설치
[[vagrant|vagrant]]을 사용한다.

# 문제 해결
- 전체화면으로 바꾸면 검은 화면만 보일 경우    
설정 -> 사용자 인터페이스 -> 작은 도구 모음 -> 전체화면/심리스 모드에서 보이기 체크해제

- Mac os Sierra 시리얼 생성    
```
$ VBoxManage setextradata "VM머신 이름" "VBoxInternal/Devices/efi/0/Config/DmiSystemSerial" "string:C17FGR2MDHJF"
```