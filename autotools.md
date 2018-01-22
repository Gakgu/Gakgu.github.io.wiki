# autotools란?
Makefiles를 만드는 GNU build system이다.

# 구성
- **automake**    
Makefile.am으로 Makefile.in을 생성하는 프로그램
- **autoconf**    
configure.am을 만드는 프로그램
- **libtool**    

# Makefile 만들기
1. 프로젝트 디렉토리에 최상위 Makefile.am을 작성
```
$ vim Makefile.am
```
2. 하위 디렉토리에 Makefile.am을 작성
```
$ vim src/Makefile.am
```
3. 프로젝트 디렉토리에서 autoscan을 이용하여 configure.scan을 생성
```
$ autoscan
```
4. configure.scan을 configure.ac로 이름 변경
```
mv configure.scan configure.ac
```
5. configure.ac에서 다음을 편집 및 추가
```
AC_INIT(hello, 1.0, gakgu@google.com)
AM_INIT_AUTOMAKE(hello, 1.0)
```
6. 다음 3가지 프로그램을 사용한다.
```
$ aclocal
$ autoheader
$ autoconf
$ automake --foreign --add-missing --copy
```
7. Makefile을 만든다
```
$ ./configure
$ make
$ make install
```