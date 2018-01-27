# ssh란?
Secure Shell의 약자로 원격으로 다른 컴퓨터에 접속할 수 있게 해주는 프로그램이다.

# ssh server
- **서비스 시작**
```
$ systemctl start sshd.service
$ systemctl enable sshd.service
```
- **Gui 허용**

`/etc/sshd/sshd_config`에 다음과 같은 내용 추가 혹은 주석 제거
```
X11Forwarding yes
```

# ssh client
- **접속**
    - linux    
`ssh -p 22 User@127.0.0.1`
    - windows    
iPuTTY 사용
- **gui 사용하기**
    - linux    
-X 옵션을 사용한다.    
`ssh -p -X 22 User@127.0.0.1`
    - windows    
  1. xming 설치 및 실행
  2. Connection -> SSH-> X11에서 `X11forwarding` 체크, X display location에 `localhost:0.0` 입력

# 기타 사용법
- 파일 보내기    
```
$ scp File User@127.0.0.1:Directory
```
- 파일 받기    
```
$ scp User@127.0.0.1:File Directory
```