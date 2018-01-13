### nimf란?
한국어 입력이 가능한 입력기이다.

### 설치
윈도우 매니저를 끄고 다음과 다음과 같이 입력한다.
```
$ yaourt -S nimf-git
```
.xinitrc에 다음 내용을 추가한다.
```
$ vim ~/.xinitrc
```
> export GTK_IM_MODULE=nimf    
> export QT4_IM_MODULE="nimf"    
> export QT_IM_MODULE=nimf    
> export XMODIFIERS="@im=nimf"    
> nimf-daemon

### 참고
위의 모든 내용은 [아치위키(nimf)](https://wiki.archlinux.org/index.php/Nimf_(%ED%95%9C%EA%B5%AD%EC%96%B4))나 [git(nimf)](https://github.com/cogniti/nimf)에서 더 자세하게 알 수 있다.