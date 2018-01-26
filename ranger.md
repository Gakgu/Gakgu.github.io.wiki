# ranger란?
vim과 유사한 터미널용 파일탐색기이다.

# 설치
```
pacman -S ranger
```

# 옵션
- **터미널 디렉토리를 ranger에서 마지막으로 탐색했던 디렉토리로 바꾸기** [(참고)](https://superuser.com/questions/1043806/is-it-possible-to-exit-from-ranger-file-explorer-back-to-command-prompt-but)    
`~/.bashrc`에 다음을 추가 
```
alias ranger='ranger --choosedir=$HOME/.rangerdir; LASTDIR=`cat $HOME/.rangerdir`; cd "$LASTDIR"'
```