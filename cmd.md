# 한국 지역에서 폰트 추가
## 윈도우 10 미만
regedit에서 다음을 수행한다.
1. `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Fonts`에서 폰트 목록 확인.
2. `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Console\TrueTypeFont`에서 폰트를 추가하되 이름을 0, 00, 000 ... 같이 0을 이어붙인 형태로 짓는다.
## 윈도우 10
