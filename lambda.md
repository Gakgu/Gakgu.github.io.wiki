# 개요
일시적인 함수


# 예제
## C++

    #include <vector>
    #include <algorithm>
    using namespace std;
  
    int main()
    {
      vector<int> num = { 1, 2, 3, 4 };
      int sum = 0;
      auto lamda = [&sum](int i) { sum += i; };
      
      lambda(1);
      for_each(num.begin(), num.end(), lambda);
    
      return 0;
    }

## Python

    sum = lambda x, y: x + y
    sum(1, 2)
