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
