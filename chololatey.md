# 설치
## cmd
```
>> @"%SystemRoot%\System32\WindowsPowerShell\v1.0\powershell.exe" -NoProfile -InputFormat None -ExecutionPolicy Bypass -Command "iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))" && SET "PATH=%PATH%;%ALLUSERSPROFILE%\chocolatey\bin"
```
## powersheel
```
>> Get-ExecutionPolicy
>> Set-ExecutionPolicy AllSigned
>> Set-ExecutionPolicy Bypass -Scope Process -Force; iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))
```

# 명령어

명령어|설명
---|---
chocolatey upgrade chocolatey|업그레이드
choco search [패키지]|검색하기
choco install [패키지]|설치하기
choco uninstall [패키지]|삭제하기
choco list --local-only [패키지]|설치된 패키지 목록