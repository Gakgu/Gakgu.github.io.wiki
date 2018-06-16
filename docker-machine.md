# docker-machine이란?
도커를 가상머신으로 실행할 때 필요한 도커 서버
# 사용법
- 도커 서버 생성
```
docker-machine create -d virtualbox dev
```
- 도커 환경설정    
매번 설정해야 한다.
```
docker-machine env --shell powershell dev | iex
```
- 도커 서버에 직접 접근
```
docker-machine ssh dev
```