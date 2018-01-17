# sdcv란?
console version of StarDict의 줄임말로 터미널에서 사용 가능한 StarDict 기반의 사전이다.

# 설치
- sdcv 설치    
```
$ pacman -S sdcv
```
- 사전 설치    
[여기](http://download.huzheng.org/ko/)에서 사전을 다운받는다.    
```
$ mkdir -p ~/.stardict/dic
$ tar -xvf 사전 -C ~/.stardict/dic
```

# sdcv 입력 없이 검색하기
`~/.bashrc`에 다음을 추가
```
command_not_found_handle () {
  sdcv $1
}
```
주의 - 이 방법은 버그가 있으므로 사용하지 않습니다.