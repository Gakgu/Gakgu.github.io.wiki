# 개요
라우팅 테이블을 확인하는 명령어.


# route table 확인
- 윈도우 :

        $ route

- 리눅스 :

        $ route


# routing table 추가, 제거
- Default Gateway 추가, 제거

        $ route add default gw x.x.x.x
        $ route del default gw x.x.x.x

- network path 추가, 제거

        $ route add -net x.x.x.x netmask x.x.x.x gw x.x.x.x
        $ route del -net x.x.x.x netmask x.x.x.x gw x.x.x.x

        $ route add -net x.x.x.x netmask x.x.x.x 'interface'
        $ route del -net x.x.x.x netmask x.x.x.x 'interface'

- host path 추가, 제거

        $ route add -host x.x.x.x dev 'interface'
        $ route del -host x.x.x.x dev 'interface'

