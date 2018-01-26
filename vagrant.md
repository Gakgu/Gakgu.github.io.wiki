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
- **vagrant ssh**

ssh를 사용하여 가상머신으로 접속한다.
```
default port     : 2222
default id       : vagrant
default passward : vagrant
```