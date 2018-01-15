### i3wm이란?
타일형 윈도우 매니저이다.

### i3 gaps란?
i3의 변종으로 타일간 거리가 있다.

### 설치
i3wm 혹은 i3 gaps 중 하나를 선택해서 설치한다.
#### i3wm 설치
```
$ pacman -S i3-wm
$ echo exec i3 >> ~/.xinitrc
```
#### i3 gaps 설치
```
$ pacman -S i3-gaps
$ echo exec i3 >> ~/.xinitrc
```

### 실행
```
$ startx
```

### 로그인 시 자동 실행
```
echo startx >> ~/.bash_profile
```

### 설정
```
$ vim ~/.config/i3/config
```
##### font 변경
```
font consolas 12
```
##### i3bar를 tint2로 대체
```
bar {    
    mode hide    
    modifier none    
    status_command tint2    
}
```
##### gap 추가 (i3-gaps만 가능)
```
gaps inner 10    
gaps outer 10    
smart_gaps on
```
##### 자동 마우스 포커스 비활성화
```
focus_follows_mouse no
```
##### 키 설정
- 기존 키 제거
```
bindsym $mod+Shift+q kill
```
- 새로운 키 추가
```
bindsym $mod+F4 kill
bindsym $mod+button3 kill
```