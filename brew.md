# brew란?
Mac의 패키지 관리자

# 설치
```
$ ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

# 사용법
- 패키지 설치    
`$ brew install <패키지>`
- 패키지 설치 옵션 확인    
`$ brew options <패키지>`
- 패키지 삭제    
`$ brew remove <패키지>`
- 패키지 정보    
`$ brew info <패키지>`
- 설치한 패키지의 최신버전을 설치    
`$ brew upgrade <패키지>`
- 설치한 패키지 목록    
`$ brew list` or `$ brew ls`
- Homebrew 업데이트    
`$ brew update`
- 시스템 문제 확인    
`$ brew doctor`
- 설치된 패키지의 최신 패키지 버전 확인    
`$ brew outdated`
- 패키지 과거버전을 제거    
`$ brew cleanup`
- 도움말    
`$ brew help`