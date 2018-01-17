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
ssh -p 22 id@ip_addr
```

# 내부 명령어
### scp
- 파일 보내기    
```
$ scp File User@127.0.0.1:Directory
```
- 파일 받기    
```
$ scp User@127.0.0.1:File Directory
```