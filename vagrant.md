# vagrant란?

# Box 설치
```
$ pacman -S vagrant
```
1. vagrant 설치
2. [공식 홈페이지](https://www.vagrantup.com/)에서 해당되는 박스를 검색하고 설치한다.   
```
$ vagrant init gobadiah/macos-sierra
$ vagrant up
```

# 사용법
- vagrant ssh
ssh를 사용하여 가상머신으로 접속한다.
```
default port     : 2222
default id       : vagrant
default passward : vagrant
```