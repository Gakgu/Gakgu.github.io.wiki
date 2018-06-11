# C++ 컴파일러를 이용하여 라이브러리 파일 생성하기
## deploytool 사용하기
```
>> deploytool
```
## 컴파일러 위치 설정
만약 컴파일러를 못 찾을 경우 다음과 같이 직접 위치를 알려주어야 한다.    
변수 이름은 deploytool에서 라이브러리 생성에 실패할 경우 로그에서 확인할 수 있다.
```
>> setenv("VS120COMNTOOLS", "C:\Program File ...")
```