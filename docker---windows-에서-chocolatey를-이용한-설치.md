# 설치
1. chocolatey 설치
2. 도커 클라이언트, 도커 머신, 가상 머신 설치

        $ choco install -y docker docker-machine virtualbox

3. 도커 머신 만들기

        $ docker-machine create -d virtualbox dev

4. 도커 머신에 연결

        $ docker-machine env --shell powershell dev | iex

5. docker 사용
