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
1. Makefile.am 작성
```
$ vim project_dir/Makefile.am
$ vim project_dir/src/Makefile.am
...
```
2. configure.ac 작성
```
$ autoscan
$ mv configure.scan configure.ac
$ vim configure.ac
```
3. configure 생성
```
$ aclocal
$ autoheader
$ autoconf
$ automake --foreign --add-missing --copy
```
4. 설치
```
$ ./configure
$ make
$ make install
```

-----------------------------------------
```
AC_INIT(hello, 1.0, gakgu@google.com)
AM_INIT_AUTOMAKE(hello, 1.0)
```