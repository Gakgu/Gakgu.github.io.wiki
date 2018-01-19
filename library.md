# Library란?
개발시 공통적으로 사용되는 기능들을 모듈화 한 파일들을 가리킨다.

# 종류
### Windows
- 정적 라이브러리(static library)
- 동적 링크 라이브러리(dynamic-link library)
### Linux
- 정적 라이브러리(static library)
- 공유 라이브러리(shared library)

# 확장자
|OS|static extension|shared extension|
|--|---------|----|
|windows|~.lib|~.dll|
|linux|lib~.a|lib~.so|

# 라이브러리 만들기
### Linux
- static library
```
$ gcc -c A.c B.c C.c
$ ar -rc libstatic.a A.o B.o C.o
```
- shared library
```
$ gcc -c -fPIC share.c
$ gcc -shared -Wl,-soname,libshare.so -o libshare.so.x.x.x share.o
```

# 공유 라이브러리의 이름
### linux
- **soname**
- **Major Number**
- **Minor Number**

# 공유 라이브러리 사용법
### linux
- ld.so.conf 사용
1. `/etc/ld.so.conf`에 공유 라이브러리가 있는 디렉토리를 추가한다.    
2. `ldconfig`명령어를 사용한다.    
```
$ ldconfig
```