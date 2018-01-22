# autotools란?
Makefiles를 만드는 GNU build system이다.

# 구성
- **automake**    
- **autoconf**    
- **libtool**    
- **기타 보조 도구**
    - autoscan
    - aclocal
    - autoheader

# 사용법
**1. Makefile.am 작성**
```
$ vim project_dir/Makefile.am
$ vim project_dir/src/Makefile.am
...
```
**2. configure.ac 작성**
```
$ autoscan
$ mv configure.scan configure.ac
$ vim configure.ac
```
**3. configure 생성**
```
$ aclocal
$ autoheader
$ autoconf
$ automake --foreign --add-missing --copy
```
- automake 옵션

|option|detail|
|------|------|
|--foreign|기타 표준 문서들을 작성하지 않아도 된다.|
|--add-missing|누락된 표준 패키지 파일을 추가시켜준다.|
|--copy|--add-missing과 함께 사용되며 누락된 표준 패키지 파일을 복사한다. (default is symlink)|

**4. 설치**
```
$ ./configure
$ make
$ make install
```
- configure 옵션

|option|detail|
|------|------|
|--prefix=_DIRECTORY_|지정한 디렉토리에 설치한다.|
# 기타 작성해야 하는 문서들
- **INSTALL**
- **NEWS**
- **README**
- **ChangeLog**
- **TODO**
- **AUTHORS**
- **README**
발전방향
**

# Makefile.am 문법
# configure.ac 문법