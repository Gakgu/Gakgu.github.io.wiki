# pkg-config란?
라이브러리 조회 프로그램이다.

# 설치
```
pacman -S pkg-config
```

# 자주 쓰이는 옵션
#### --list-all    
모든 라이브러리를 찾는다. grep 명령어와 같이 사용된다.
#### --cflags    
헤더 파일을 찾아서 추가한다.(gcc의 -I 옵션)
#### --libs    
라이브러리 파일을 찾아서 추가한다. (gcc의 -l 옵션)

# GCC와의 연동 예제
```
gcc main.c -o main `pkg-config --cflags --libs python3`
```