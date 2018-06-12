# 설치
- python
- pip
  - pyinstaller
  - PyQt5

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