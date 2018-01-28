# vagrant란?
가상 머신의 작성, 관리를 보조하는 프로그램이다.

# 설치
```
$ pacman -S vagrant
```
# 가상 머신 작성
[공식 홈페이지](https://www.vagrantup.com/)에서 해당되는 박스를 검색하고 설치한다.   
```
$ vagrant init jhcook/macos-sierra
$ vagrant up
```
※ 예제로 쓰인 `jhcook/macos-sierra`는 USB2.0 오류가 있다. 설정에서 체크해제한 후 사용하자.

# 가상 머신 관리
- **vagrant up/halt**    
가상 머신을 설치하거나 실행/종료한다.

- **vagrant ssh**    
ssh를 사용하여 가상머신으로 접속한다.
    - **default Id**    
vagrant
    - **default Passward**    
vagrant
    - **default Port**    
2222
    - `Vagrantfile`을 수정하여 포트를 변경할 수 있다.
```
config.vm.network :forwarded_port, host: 2222, guest: 22
```

- **vagrant snapshot list/save/restore/push/pop**    
스넵샷을 사용한다.