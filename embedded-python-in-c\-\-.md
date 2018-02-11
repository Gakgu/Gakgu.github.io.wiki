모든 내용은 [Embedded Python: Using C API](http://www.smallake.kr/wp-content/uploads/2014/09/embedded_python_using_c_api.pdf) 참고
# 함수
- Py_Initialize()
파이썬 라이브러리 초기화 함수. 시작할 때 한 번 호출해줘야 한다.
- Py_Finalize()
파이썬 라이브러리 마무리 함수. 
- Py_IsInitialized()
라이브러리가 초기화 됐는지 함수.
- PyRun_SimpleString()
파이썬 문법을 직접 사용할 수 있는 함수.

# 예제
- hello.cpp    
```
$ g++ main.cpp -o main `pkg-config --cflags --libs python3`
```
```
#include <Python.h>

int main()
{
  Py_Initialize();
  if(Py_IsInitialized())
  {
    PyRun_SimpleString("print (\'Hello, Python!\')");
    Py_Finalize();
  }
  return 0;
}
```
