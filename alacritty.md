### alacritty란?
터미널 에뮬레이터의 한 종류이다.

### 설치
```
yaourt -S alacritty-git
```

### i3wm과의 호환성
i3에서 alacritty는 기본적인 에뮬레이터에 포함되지 않으므로 반드시 명시해줘야 한다.
```
echo export TERMINAL="alacritty" >> ~/.bash_profile
```

### Bug
무슨이유인지 모르겠지만 $mod+return으로 에뮬레이터 호출되지 않고 있다.