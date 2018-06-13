# pip 미러 서버 이용하기
pip 설정 파일을 수정한다.
## pip 설정 파일 경로
- windows    
`%APPDATA%\pip\pip.ini`
- linux    
`~/.pip/pip.conf`
## 수정(생성)할 내용
```
[global]
index-url=http://ftp.daumkakao.com/pypi/simple
trusted-host=ftp.daumkakao.com
```

# C++ 소스 불러오기 예제
mycpp.cpp 작성
```
extern "C"
{
  void CppFunc(){};
}
```
mycpp.dll 만들기
```
g++ -c -fPIC mycpp.cpp -o mycpp.o
g++ -shared -Wl,-soname,libmycpp.a -o mycpp.dll  mycpp.o
```
~.py 파일 작성
```
from ctypes import cdll
lib = cdll.LoadLibrary('./mycpp.dll')
lib.CppFunc()
```