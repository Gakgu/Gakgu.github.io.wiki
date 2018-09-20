# 개요
부팅 시스템.

# 부팅시 grub 메뉴 생략
/boot/grub/grub.cfg를 수정해준다.

    GRUB_TIMEOUT=0

다음 명령어를 실행해 적용시킨다.

    $ update-grub2
