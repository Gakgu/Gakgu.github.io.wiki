# 개요
윈도우의 터미널 에뮬레이터.


# Consolas 폰트 추가
## 윈도우 10 미만
regedit에서 다음을 수행한다.

    HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Fonts에서 폰트 목록 확인.
    HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Console\TrueTypeFont에서 폰트를 추가하되 이름을 0, 00, 000 ... 같이 0을 이어붙인 형태로 짓는다.

## 윈도우 10
제어판 -> 시계 및 국가 -> 국가 또는 지역 -> 관리자 옵션 -> 시스템 로캘 변경 -> 세계 언어 지원을 위해 Unicode UTF-8 사용 체크
