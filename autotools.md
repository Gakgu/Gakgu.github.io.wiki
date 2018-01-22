# autotools란?
Makefiles를 만드는 GNU build system이다.

# 구성
- **automake**    
Makefile.am으로 Makefile.in을 생성하는 프로그램
- **autoconf**    
configure.am을 만드는 프로그램
- **libtool**    

# 사용법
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