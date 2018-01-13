### yaourt란?
Arch의 AUR서버를 이용할 수 있는 패키지 매니저이다.
### 설치방법
```
$ vim /etc/pacman.conf
```
다음 내용을 추가한다.
> [archlinuxfr]    
> SigLevel = Never    
> Server = http://repo.archlinux.fr/$arch
```
$ pacman -Sy yaourt
```