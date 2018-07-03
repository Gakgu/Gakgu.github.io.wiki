# 내부 모듈
## os
### 1. 개요
os와 관련된 함수를 호출할 수 있는 모듈이다.
### 2. 함수
  - os.listdir(_path_)    
    디렉토리에 있는 파일들을 리스트 형식으로 리턴한다.
  - os.path.join(_str1_, _str2_)    
    str1과 str2 사이에 sep 문자를 붙여 리턴한다.
  - os.walk(_path_, _topdown=True_)    
    path에 대한 모든 하위 디렉토리의 정보를 3개의 튜플(dirpath, dirnames, filenames)로 반납한다.
```
for dirpath, dirname, filenames in os.walk(".")
    ...
```
    
### 3. 변수    
  - os.sep    
    '/', '\\' 같은 os마다 다른 경로를 표시하는 특수문자를 리턴한다.
## threading
### 1. 개요
파이썬의 쓰레드를 담당하는 하이레벨 쓰레드 모듈이다. 내부적으로 로우레벨 쓰레드 모듈인 Thread를 가지고 있다.
### 2. 사용법
```
import threading

def Func(i, j)
    ...

t = threading.Thread(target=Func, args=(1, 2))
t.daemon = True
t.start()
```

## time
### 1. 개요
시간을 담당하는 모듈이다.
### 2. 사용법
```
import time

time.time()
```
# 외부 모듈
## PyQt5