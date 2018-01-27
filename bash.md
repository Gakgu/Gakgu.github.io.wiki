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
### .bashrc
- grep 컬러    
`alias grep='grep --color=auto'`    
- 시작 위치    
`cd ~/Desctop/`    

### .bash_profile
- 자동 startx    
`startx`    

# 명령어 응용
- 디렉토리의 파일 내 문자열 검색
```
$ grep -rin [string] [directory]
```
- abc를 def로 치환(substitute)한다. 단, 같은 이름의 파일로는 저장할 수 없다.
```
$ sed 's/abc/def/' [file1] > [file2]
```
- 하위 디렉토리의 파일 트리 보기
```
$ tree -L 1
```