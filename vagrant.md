# 개요
가상 머신의 작성, 관리를 보조하는 프로그램이다.


# 가상 머신 작성
https://www.vagrantup.com 에서 해당되는 박스를 검색하고 설치한다.

    $ vagrant init jhcook/macos-sierra
    $ vagrant up


# 가상 머신 관리
## 실행, 종료

    vagrant up/halt

## ssh 접속
1. 명령어

        vagrant ssh

2. 기본값
- default Id :  
  vagrant

- default Passward :  
  vagrant

- default Port :  
  2222

포트는 `Vagrantfile`을 수정하여 변경할 수 있다.

    config.vm.network :forwarded_port, host: 2222, guest: 22

## 스넵샷
    vagrant snapshot list/save/restore/push/pop
