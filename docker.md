# Docker란?
반가상머신이다.

# 설치
```
$ pacman -S docker
$ systemctl start docker.service
$ systemctl enable docker.service
$ usermod -G docker 유저이름
```

# 아치리눅스 설치 및 접속
```
$ docker pull archlinux/base
$ docker create -v 호스트디렉토리:게스트디렉토리 -p 3182 -ti --name arch --hostname docker archlinux/base /bin/bash
$ docker start arch
$ docker attach arch
```

# 자주 쓰이는 명령어
|command      |describe|
|-------------|------|
|docker create|컨테이너를 생성한다|
|docker start |컨테이너를 활성화한다|
|docker attach|컨테이너에 진입한다|
|docker run   |컨테이너를 생성하고 활성화 한 후 진입한다|
|docker commit|현재 컨테이너를 커밋한다|
|docker search|이미지를 찾는다|
|docker pull  |이미지를 다운받는다|
|docker images|보유한 이미지 목록을 본다|
|docker ps    |실행되고 있는 컨테이너 목록을 본다|
|docker ps -a |보유한 컨테이너 목록을 본다|
|docker rm    |컨테이너를 삭제한다|
|docker rmi   |이미지를 삭제한다|

# boot2docker를 ssh로 접속하기
1. VirtualBox의 도커 머신에서 네트워크 설정 -> 고급-> 포트포워딩에서 host ip에 적힌 127.0.0.1을 지우고 포트 번호를 확인한다.
2. putty로 접속한다. 디폴트 아이디와 비밀번호는 다음과 같다.
- id     : docker
- passwd : tcuser

# boot2docker에서 gui 띄우기
1. 도커 컨테이너 생성할 때 DISPLAY 변수를 공유한다.
```
docker create -e DISPLAY=$DISPLAY -ti --name arch --hostname docker archlinux/base /bin/bash
```
2. 컨테이너 안에서 DISPLAY변수를 (호스트pc의 ip주소):(xming의 display 번호) 으로 설정한다.
```
$ export DISPLAY=121.111.111.111:0
3. xming에서 no access controll을 체크한다.
```