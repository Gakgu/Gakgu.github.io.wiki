# 정의
arch linux의 aur서버를 이용할 수 있는 패키지 매니저.


# 개요
aur 서버를 이용할 수 있는 패키지 매니저 중에서 가장 대중적인 프로그램이다.


# 설치
## 방법 1
/etc/pacman.conf의 맨 아랫줄에 다음 내용을 추가한다.

    [archlinuxfr]    
    SigLevel = Never    
    Server = http://repo.archlinux.fr/$arch

## 방법 2
```
# pkgconfig 업데이트
sudo pacman -Sy pkgconfig

# package-query 설치
git clone https://aur.archlinux.org/package-query.git
cd package-query
makepkg -si

# yaourt 설치
cd ..
git clone https://aur.archlinux.org/yaourt.git
cd yaourt
makepkg -si
```


# 사용 방법
기본적인 사용 방법은 pacman과 같다.

## gpg 오류가 날 경우
### 방법 1
gpg --recv-keys [key]

### 방법 2
makepkg단계에서 패키지의 키에 문제가 생길 경우 다음과 같은 명령어로 키를 확인하는 작업을 무시할 수 있다.

    $ yaourt --m-arg "--skippgpcheck" -S [package]

