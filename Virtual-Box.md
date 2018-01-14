### Virtual Box란?
가상머신이다.

### Guest Arch Linux
UEFI 모드로 설치하기 위해 설정에서 EFI를 활성화 시킨 후 설치를 진행한다.    
첫 번째 부팅 후 UEFI Shell이 나타나면서 부팅이 안 될 수가 있는데 해결방법은 다음과 같다. [(참고)](https://bbs.archlinux.org/viewtopic.php?id=158003)
```
$ mv /boot/EFI/grub /boot/EFI/BOOT
$ mv /boot/EFI/BOOT/grub_x64.efi /boot/EFI/BOOT/bootx64.efi
```