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
$ docker create -v /c/Users/gakgu/Documents/DockerSharedDir:/home/gakgu/DockerSharedDir -ti --name arch --hostname arch gakgu/arch /bin/bash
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
- host(windows)에서    
xming을 실행할 때 no access controll을 체크

- docker container에서    
호스트 운영체제가 가지고 있는 ip주소와 xming의 디스플레이 숫자를 다음과 같이 입력한다.
```
$ export DISPLAY=121.140.109.92:0
```

# docker push하기
1. 도커 허브에서 레포지터리를 생성한다.
2. 터미널에서 로그인한다.
```
$ docker login
```
3. 푸쉬
```
$ docker push gakgu/arch
```

# Dockerfile 명령어
# Dockerfile 생성하기

## 명령어
- 기반 이미지 설정
```
FROM 도커이미지
```
- 작성자 정보 설정
```
MAINTAINER 정보
```
- 이미지 생성시 FROM에서 설정한 이미지에서 명령어 실행. 여러번 가능하다.
```
RUN 명령어
```
- 컨테이너 시작시 명령 혹은 스크립트 실행. 한 번만 가능하다.
```
CMD 명령(스크립트)
```
- 포트포워딩. docker run 명령어를 사용할 때 -p 옵션을 함께 사용해야 한다.
```
EXOPSE 포트1
EXPOSE 포트2 포트3
```
- RUN, CMD, ENTRYPOINT에서 설정한 명령어가 실행될 디렉토리 설정
```
WORKDIR 디렉토리
```
- 환경변수 설정
```
ENV 환경변수 값
```
- 파일 추가. URL 경로를 지정 가능하며 `.tar` 같은 압축파일은 압축이 해제된다.    
복사할 파일은 빌드 하고 있는 디렉토리 내에 존재하는 파일만 선택 가능하다.
```
ADD "복사할 파일 경로" "이미지에서 파일이 위치할 경로"
```
- 파일 추가. URL 경로는 사용할 수 없으며 압축파일 또한 해제되지 않는다.
```
COPY "복사할 파일 경로" "이미지에서 파일이 위치할 경로"
```
- 컨테이너가 시작되었을 때 실행할 명령 또는 스크립트. `솔직히 잘 모르겠다`
```
ENTRYPOINT 명령어
```
- 명령을 실행할 사용자 계정 설정
```
USER 계정명
```