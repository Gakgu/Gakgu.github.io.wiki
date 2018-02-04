# boost::filesystem이란?
C++의 boost 프로젝트 안에 포함되어 있는 파일 시스템 관련 라이브러리이다.

# 사용법
- 헤더
```
# include <boost/filesystem.hpp>
```
- 링크
  - libboost_system.so
  - libboost_filesystem.so

# 사용법
- path
```
using boost::filesystem::

// 파일 이름
path path::filename();

// 파일 확장자 (.까지)
path path::extension();

// 현재 디렉토리
path initial_path();

// 부모 디렉토리
// 마지막 separator 이후를 지운다.
path path::parent_path();

// separator
path path::preferred_separator;

// path 더하기
path_1 = path_2 / path_3;
```
- **함수**
```
// 디렉토리 안의 파일 겸색
for(directory_entry &x : directory_iterator([경로]))
  x.path().~~~~;

// 파일 존재 확인
bool exists(path &p);

// 디렉토리 여부 확인
bool is_directory(path &p);
```