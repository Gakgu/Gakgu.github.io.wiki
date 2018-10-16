# 개요
부팅 시스템.


# Live-CD로 설정 변경하기
/mnt/etc/fstab에서 boot파티션이 존재하는지 확인하고 다음을 진행한다.    
만약 존재하지 않는다면 다음 중 부트파티션을 마운트하는 과정을 생략해도 된다.

    $ sudo mount /dev/sdx /mnt
    $ sudo mount --bind /dev/ /mnt/dev
    $ sudo mount --bind /sys /mnt/sys
    $ sudo mount --bind /proc /mnt/proc
    $ sudo mount /dev/sdx /mnt/boot
    $ sudo chroot /mnt
    # sudo update-grub2


# Tip
## 부팅시 생략
/boot/grub/grub.cfg를 수정해준다.

    GRUB_TIMEOUT=0

다음 명령어를 실행해 적용시킨다.

    $ update-grub2
