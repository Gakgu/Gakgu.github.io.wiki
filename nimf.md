# 개요
한국어 입력이 가능한 입력기이다.

# 기본 설정
~/.xinitrc 에 다음 내용을 추가한다. 윈도우 매니저를 실행하기 전에 추가해야 한다.

    export GTK_IM_MODULE=nimf    
    export QT4_IM_MODULE="nimf"    
    export QT_IM_MODULE=nimf    
    export XMODIFIERS="@im=nimf"    
    nimf-daemon

