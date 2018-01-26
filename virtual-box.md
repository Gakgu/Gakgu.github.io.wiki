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
## vagrant 사용
```
$ pacman -S vagrant
```
1. vagrant 설치
2. [공식 홈페이지](https://www.vagrantup.com/)에서 해당되는 박스를 검색하고 설치한다.   

example) Mac OS 설치
```
$ vagrant init gobadiah/macos-sierra
$ vagrant up
```