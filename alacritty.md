# 정의
리눅스 터미널 에뮬레이터 프로그램이다.


# 개요
GPU를 사용하기 때문에 매우 빠른 속도로 렌더링된다.


# i3wm과의 호환성
i3에서 alacritty는 기본적인 에뮬레이터에 포함되지 않으므로 반드시 명시해줘야
한다.

```
$ echo export TERMINAL="alacritty" >> ~/.bash_profile
```

# Bug
무슨이유인지 모르겠지만 $mod+return으로 에뮬레이터 호출되지 않고 있다.

