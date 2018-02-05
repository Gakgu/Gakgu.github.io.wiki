### terminal emulator란?
GUI 환경에서 텍스트 명령을 사용할 수 있게 해주는 프로그램이다.

### 종류
[[alacritty|alacritty]]    
[[termite|termite]]

### Prompt 설정
`~/.bachrc`에 다음을 추가한다.    
`PS1='\n\[\e[32m\][\[\e[m\]\[\e[32m\]\A\[\e[m\]\[\e[32m\]] \[\e[m\]\[\e[31m\]\u\[\e[m\] in \[\e[33m\]$PWD\[\e[m\]\n> '`    
[참고](http://ezprompt.net/)