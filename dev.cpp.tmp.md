

# Tutorials

## background

* typename keyword 
  -  typename 키워드는 .. ... 은 타입이다! 를 알려 주는 용도
  - dependent name 이라 고 한다. ( vs non-dependent name -> int) 

```
template <class T>
void foo() {
   typename T::iterator iter;
   ...
}
```



## [Open C++, hangout study](https://github.com/ghjang/ghjang.github.com/blob/master/_posts/2017-03-10-about-cpp-template-metaprogramming.md)

- [발표 자료](https://github.com/ghjang/cpp_practical_tmp_study)


- static_assert
- type alias
- metafunction 
  - numeric calculation: xxx::value
  - type calculation   : xxx::type  using f_t = Args<>::type 
  - metafunction forwarding - through inheritance. 

* [2일차 영상](https://www.youtube.com/watch?v=ZB2ODnID8O8)
  - [04. length](https://github.com/ghjang/cpp_practical_tmp_study/blob/master/src/04_length.h)
  - [05. ]()
    - SFINAE > expr sfinae and type sfinae.


  - [06. type_traits](https://github.com/ghjang/cpp_practical_tmp_study/blob/master/src/06_type_traits.cpp)



* [part 3](https://www.youtube.com/watch?v=0ZiEcQbdHO4)
  - integer_sequence -> index_sequence
  - variable template 


`constexpr` vs `const` vs metafunction (fact<0>::value)
- metafunction 들은 인자들이 반드시 상수여야 하며, 컴파일 타임에만 동작한다.  
- constexpr 함수는 runtime에서도 동작한다. 


- constexpr variable & constexpr functions 이것 들은 literal type 에 관련 되어야 한다. 
- void, scalar, array of literal, etc 복잡한 규칙들
- `constexpr`은 runtime 


```
constexpr std::size_t iterative_factorial(std::size_t i)
{
    std::size_t val = 1;
    for ( ; i; --i) {
        val *= i;
    }
    return val;
}

template<std::size_t... i>
constexpr std::size_t factorials[sizeof...(i)] = {
  iterative_factorial{i}...
}
```



## Exercises..

```cpp
#include <type_traits>
#include <iostream>
#include <functional>
#include <tuple>


template <int N, typename... Types> struct p;

template <int N> struct p <N, int> {
    static void value() {
        std::cout << "integer " << N << std::endl;
    }
};

template <int N> struct p <N, float> {
    static void value() {
        std::cout << "float " << N << std::endl;
    }
};

template <int N, typename X, typename Xs> struct p <N, X, Xs> {
    static void value() {
        p< N, X>::value();
        p< N+1, Xs>::value();
    }
};

template <int N, typename X, typename... Xs> struct p <N, X, Xs...> {
    static void value() {
        p< N, X>::value();
        p< N+1, Xs...>::value();
    }
};

template<typename... Args> struct k{
    static void value() {
        p<0, Args...>::value();
    }
};

template<typename... Args> 
void warp(Args... arg) {
    p<0, Args...>::value();
}


int main(){
    // p<0, int, float, int, float >::value();
    k<int, float, int, float >::value();
    warp(11, 11.4f);
}
```

