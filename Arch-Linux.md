# 목록
- ### 아치 리눅스 설치
  - ##### 파티션
    - 파티션 나누기
    - 파티션 포맷
    - 파티션 마운트

  - ##### 설치
    - 미러 설정
    - 기본 패키지 설치
  - ##### 부팅 설정
    - 자동 마운트
    - 부트로더
  - ##### 기타 설정
    - 키맵
    - 지역
    - 시간
    - pacman
    - 인터넷
    - 계정

- ### 쓸만한 프로그램

# 아치 리눅스 설치

## 파티션
### 파티션 나누기  
### 파티션 포맷
### 파티션 마운트

## 설치
### 미러 설정
### 기본 패키지 설치

### 부팅 설정
#### 자동 마운트
#### 부트로더

### 기타 설정
#### 키맵
- console
        /etc/rc.d/
- X11 키맵

#### 지역
**/etc/locale.gen** 에서 다음 항목의 주석(#)을 제거한다.
> #ko_KR.UTF-8 UTF-8

명령어를 통해 적용한다.
> $ locale-gen

**/etc/locale.conf** 에 다음과 같이 입력하여 지역 설정을  밝힌다.
> LANG=ko_KR.UTF-8

#### 시간 동기화
- **GMT 시간 맞추기**  
> $ ln -sf /usr/share/zoneinfo/Asia/Seoul /etc/localtime

- **소프트웨어 시간 동기화**
> $ rdate -s time.bora.net

- **하드웨어 시간 동기화**
> $ hwclock --localtime --systohc

#### pacman 설정

#### 인터넷 연결
> $ systemctl start dhcpcd.service  
> $ systemctl enable dhcpcd.service

#### 계정
- 계정 추가
> $ useradd -m 계정명  

- sudo 권한 추가  
**/etc/sudoers** 에서 다음을 추가  
> 계정명 ALL=(ALL) NOPASSWD: ALL

---

# 유용한 프로그램

## 기본 프로그램

- chromium - _웹브라우저_  
- dmenu - _메뉴_
- feh - _이미지 뷰어_
- gedit - _텍스트 에디터_
- gnome-alsamixer - _사운드 제어_
- i3ww - _윈도우 매니저_
- kolourpaint - _그림판_
- mpv - _동영상 재생_
- nimf - _한글 입력기_
- pcmanfm - _파일 매니저_
- rdate - _시간 동기화_
- termite - _터미널_
- tint2 - _패널_
- virtualbox - _가상 머신_
- xfce4-screenshooter - _스크린샷_


- **그래픽 환경**
  - xorg
  - xinit
- **글꼴**
  - consolas
  - nanumgothic
- **명령어 모음**
  - sudo
  - grep

## 개발 프로그램
- clang - _컴파일러_
- docker - _반가상 머신_
- gcc - _컴파일러_
- gdb - _디버거_
- git - _버전 관리_
- make - _컴파일 보조_
- umlet - _UML 툴_
- vim - _텍스트 에디터_


- **C++ 라이브러리**
  - boost
  - sdl2
- **파이썬**
  - python3 - _인터프리터 프로그래밍 언어_
  - flake8 - _문법 검사기_
  - pyqt5 - _그래픽 라이브러리_
