# 내부 모듈
## threading
### 1. 개요
파이썬의 쓰레드를 담당하는 하이레벨 쓰레드이다. 내부적으로 로우레벨 쓰레드 모듈인 Thread를 가지고 있다.
### 2. 사용법
```
import threading

def Func(i, j)
    ...

t = threading.Thread(target=Func, args=(1, 2))
t.daemon = true
t.start()
```
# 외부 모듈
## PyQt5