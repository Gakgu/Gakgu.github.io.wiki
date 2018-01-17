# ssh란?
Secure Shell의 약자로 원격으로 다른 컴퓨터에 접속할 수 있게 해주는 프로그램이다.

# 설치
```
pacman -S openssh
```

# ssh 서버
```
$ systemctl start sshd.service
$ systemctl enable sshd.service
```

# ssh 클라이언트
```
ssh -p 22 id@ip_addr
```

# ssh 내부 명령어
### scp
- 파일 보내기    
```
$ scp File User@127.0.0.1:Directory
```
- 파일 받기    
```
$ scp User@127.0.0.1:File Directory
```