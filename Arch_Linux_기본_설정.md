## 키맵
#### console 키맵
/etc/rc.d/
#### X11 키맵
`/etc/X11/xorg.conf.d/10-keyboard.conf`에 다음과 같은 내용을 기입한다.
```
Section "InputClass"                             
    Identifier "keyboard-all"                            
    Driver "evdev"                            
    Option "XkbLayout" "kr"                            
    Option "XkbOptions" "caps:swapescape"                            
    MatchIsKeyboard "on"                            
EndSection
```

## 지역
`/etc/locale.gen` 에서 다음 항목의 주석(#)을 제거한다.
```
#ko_KR.UTF-8 UTF-8
```
명령어를 통해 적용한다.
```
$ locale-gen
```
`/etc/locale.conf` 에 다음과 같이 입력하여 지역 설정을  밝힌다.
```
$ LANG=ko_KR.UTF-8
```

## 시간 동기화
#### GMT 시간 맞추기
```
$ ln -sf /usr/share/zoneinfo/Asia/Seoul /etc/localtime
```
#### 소프트웨어 시간 동기화
```
$ rdate -s time.bora.net
```
#### 하드웨어 시간 동기화
```
$ hwclock --localtime --systohc
```

## pacman 설정
#### 미러 우선순위 변경
`/etc/pacman.d/mirrorlist`에서 자신의 지역에 해당되는 서버를 맨 위로 올린다.

#### 컬러 활성화
`/etc/pacman.conf`안의 옵션에서 Color의 주석을 제거한다.

## 인터넷 연결
```
$ systemctl start dhcpcd.service
$ systemctl enable dhcpcd.service
```

## 사용자 계정
#### 계정 추가
```
$ useradd -m 계정명
```
#### sudo 권한 추가
`/etc/sudoers` 에서 다음을 추가한다. 주석에 예제가 있으니 참고하여 작성하면 된다.
```
계정명 ALL=(ALL) NOPASSWD: ALL
```
#### 패스워드 없이 로그인
`/etc/passwd`에서 자신의 계정 오른쪽에 있는 x를 제거한다.