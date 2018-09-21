# 개요
리눅스 로그인 매니저. 리눅스의 처음 화면을 gui 로그인화면을 보여준다.

# Tip
## 로그인 생략
/etc/lightdm/lightdm.conf를 다음과 같이 수정한다.

    [SeatDefaults]
    autologin-guest=false
    autologin-user=사용자계정명
    autologin-user-timeout=0
    autologin-session=lightdm-autologin

