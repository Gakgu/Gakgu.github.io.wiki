### feh란?
간단한 이미지 뷰어다.

### 설치
```
$ sudo pacman -S feh
```

### 바탕화면 설정하기
```
$ feh --bg-scale 파일이름
```

### 자동으로 바탕화면 설정하기
`~/.xinitrc`에서 exec 명령어 전에 다음 내용을 삽입한다.
```
feh --bg-scale 파일이름(절대경로)
```

### 참고
[ArchWiki(Feh)](https://wiki.archlinux.org/index.php/feh)