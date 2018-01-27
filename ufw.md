# ufw란?
Uncomplicated Firewall의 약자로 iptables를 간단하게 설정해주는 보조프로그램이다.

# 설치
```
$ pacman -S ufw
```

# 사용방법
- 초기설정
```
$ systemctl start ufw
$ systemctl enable ufw
$ ufw default reject
$ ufw allow ssh
$ ufw enable
```

# 옵션
|option|detail|
|------|------|
|allow, reject, deny 포트|포트 열기, 포트 거절, 포트 부정|
|delete 숫자|룰 제거|
|reload|방어화벽 재시작|
|default _allow\|deny\|reject_| 기본 설정을 한다.|
|status [numbered]|사용자 룰 확인|