# Autotools란?
Makefile을 만들 수 있게 도와주는 GNU build system이다.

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
아래에서 `libtoolize`는 공유 라이브러리가 있을 때에만 사용한다.
```
$ aclocal
$ autoheader
$ libtoolize --automake --copy --force
$ autoconf
$ automake --foreign --add-missing --copy
```
**4. 설치**
```
$ ./configure
$ make
$ make install
```
**※ 명령어 옵션**    
- automake 옵션

|option|detail|
|------|------|
|--foreign|기타 표준 문서들을 작성하지 않아도 된다.|
|--add-missing|누락된 표준 패키지 파일을 추가시켜준다.|
|--copy|--add-missing과 함께 사용되며 누락된 표준 패키지 파일을 복사한다. (default is symlink)|
- configure 옵션

|option|detail|
|------|------|
|--prefix=_DIRECTORY_|지정한 디렉토리에 설치한다.|

# Makefile.am 문법
- **최상위 디렉토리의 Makefile.am**

|grammar|detail|
|-------|------|
|SUBDIRS = _src lib ..._|지정한 디렉토리에서 Makefile.am 조사한다.|

- **소스 디렉토리의 Makefile.am**

|grammar|detail|
|-------|------|
|bin_PROGRAMS = _target_|생성할 binary 파일의 이름을 정한다.|
|_target_\_SOURCES = _main.cpp src.cpp ..._|컴파일할 소스들을 지정한다.|

- **라이브러리 디렉토리의 Makefile.am**

|grammar|detail|
|-------|------|
|lib_LIBRARIES = _libXXX.a_|생성할 정적 라이브러리를 지정한다.|
|_libXXX_\_a_SOURCES = _source1 source2 ..._|정적 라이브러리를 구성할 소스를 지정한다.|
|lib_LTLIBRARIES = _libXXX.la_|생성할 공유 라이브러리를 지정한다.|
|_libXXX_\_la_SOURCES = _source1 source2 ..._|공유 라이브러리를 구성할 소스를 지정한다.|

- **공통 옵션**

|grammar|detail|
|-------|------|
|_target_\_CFLAGS = _-W -Wall_|gcc flags를 추가한다.|
|_target_\_CPPFLAGS = _-W -Wall_|g++ flags를 추가한다.|
|_target_\_LDADD = _$(top_builddir)/lib/libXXX.X_|라이브러리를 추가한다.|
|_target_\_LDFLAGS = _-L$(top_builddir)/lib_|라이브러리 디렉토리를 추가한다.|
|_INCLUDES_ = _-I(top_builddir)/include_|헤더파일 디렉토리를 추가한다.|

# configure.ac 문법
|grammar|detail|
|-------|------|
|AC_INIT(_target_, _version_, _e-mail_)|기본 정보|
|AM_INIT_AUTOMAKE(_target_, _version_)|automake를 사용하기 위한 정보|
|AC_PROG_CC|gcc가 있는지 확인한다.|
|AC_PROG_CXX|g++이 있는지 확인한다.|
|AC_PROG_RANLIB|ranlib가 있는지 확인한다. 정적 라이브러리를 만들 때 필요하다.|
|AC_PROG_LIBTOOL|libtool이 있는지 확인한다. 공유 라이브러리를 만들 때 필요하다.|