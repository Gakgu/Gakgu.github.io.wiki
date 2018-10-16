# 개요
부팅 시스템.


# Live-CD로 설정 변경하기

    $ sudo mount /dev/sdx /mnt
    $ sudo mount /dev/sys /mnt/sys
    $ sudo mount /dev/proc /mnt/proc
    $ sudo mount /dev/sdx /mnt/boot    <- 옵션
    $ sudo chroot /mnt
    # sudo update-grub2


# Tip
## 부팅시 생략
/boot/grub/grub.cfg를 수정해준다.

    GRUB_TIMEOUT=0

다음 명령어를 실행해 적용시킨다.

    $ update-grub2
