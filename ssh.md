# ssh란?
Secure Shell의 약자로 원격으로 다른 컴퓨터에 접속할 수 있게 해주는 프로그램이다.

# 설치
```
pacman -S openssh
```

# 서버 구축
```
$ systemctl start sshd.service
$ systemctl enable sshd.service
```

# 접속
```
ssh -p 22 User@127.0.0.1
```

# X window 사용하기
### Linux
ssh 옵션 -X 사용
### Windows
`/etc/sshd/sshd_config`에 다음과 같은 내용 추가 혹은 주석 제거
```
X11Forwarding yes
```
이후 Putty와 Xming을 설치해서 접속

# 파일 전송
- 파일 보내기    
```
$ scp File User@127.0.0.1:Directory
```
- 파일 받기    
```
$ scp User@127.0.0.1:File Directory
```