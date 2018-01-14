### X Window란?
리눅스에서 사용되는 그래픽 윈도우 시스템이다.

### 설치
```
pacman -S xorg xorg-server xorg-xinit
```

### Caps Lock to Ctrl
`/etc/X11/xorg.conf.d/10-keyboard.conf`에 다음과 같은 내용을 추가한다.
```
Section "InputClass"                             
    Identifier "keyboard-all"                            
    Driver "evdev"                            
    Option "XkbLayout" "kr"                            
    Option "XkbOptions" "ctrl:nocaps"                            
    MatchIsKeyboard "on"                            
EndSection
```