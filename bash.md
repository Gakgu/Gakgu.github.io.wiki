# bash란?
쉘 스크립트를 사용할 수 있는 쉘이다.

# 구성 파일
|file name|location|describe|
|---|---|---|
|.bashrc|~/|터미널을 실행할 때마다 호출되는 bash스크립트|
|.bash_profile|~/|로그인할 때 호출되는 bash스크립트|
|.bash_logout |~/|로그아웃할 때 호출되는 bash스크립트|
|.bash_history|~/|이때가지 터미널에 입력된 명령어 모음|

# 개인설정
- .bashrc
```
alias grep='grep --color=auto'
cd ~/Desctop/
```

- .bash_profile
```
export TERMINAL="alacritty'
startx
```