# Articles
- [constexpr quicksort in C++17](http://playfulprogramming.blogspot.kr/2017/06/constexpr-quicksort-in-c17.html)
  - summary: c++17으로 quick sort를 template meta programming으로 구현함. 주의 깊게 integral_constant, type-list를 활용한 예제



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



## open C++, hangout study - by 윤훈남님
- 영상 목록
  1. 
  2. [2017.04.28_template_study](https://www.youtube.com/watch?v=oI3_SS_mXDs)
  3. [2017.05.05_template_study] 
    - [ADL](http://en.cppreference.com/w/cpp/language/adl) (Argument Dependent Lookup or Koening lookup)
    - 괄호가 있다고 해서 함수 인가? 
    - 조건 
      1. ADL은 함수 이름이어야 한다.
      2. unqualified name 이어야 한다. 
        qualified -> std::swap(m1, m2) - adl 적용 불가
        unqualified -> using std::swap; swap(m1, m2) - adl 사용 가능. 



  - [2017.06.26_template_study]
    - generic programming : 알고리즘과 type을 분리 시킬 수 있다. 
    - regular type        : type과 type을 연결하는 고속도록를 연결 하기 위한 목표 타입 - integer  . 
    - type trait          : type공간 안에서 연산. type이 output.
    - policy              : type이 고정된 상태에서 값들 간의 연산. ( +, -, *, ... T() )
    - type lifting        : 특정 연산이 좀더 큰 T에 의존하도록 들어올리는 과정. 상속에서 아래는 특수화, 위로는 일반화.. 일반화 과정을 type lifting 이라고 한다. 
    - regular types
      - [slide](https://www.slideshare.net/ilio-catallo/regular-types-in-c)

  - [2017.07.03]
    - functor : 2개의 공간이 존재하고, 한개의 공간안의 패턴을 다른 공간에 맵핑 할 수 있는. 
    - category theory : 세상의 존재하는 모든 pattern 을 점과 선으로 구성 시킬 수 있다. 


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
  - 10.tuple 
    - tuple-like : std::pair, std::array 에 동등한 tuple api들을 적용 할 수 있다. 
    - boost fusion은 tuple을 기반한 operation을 제공한다. 사용자 정의 struct에 index로 item을 적용 시킬 수 있다.
    - custom structure -> tuple 변환: structured binding을 통해 to_tuple참고 할 것. 
    - 


```
auto t = std::make_tuple(1,1,1);
auto size = std::tuple_size<decltype(t)>();
std::tuple_element_t(2, decltype(t));
```



### decltype vs. result_of & declval
- `result_of` :  was introduced in Boost, and then included in TR1, and finally in C++0x. Therefore result_of has an advantage that is backward-compatible (with a suitable library).

- `decltype` : is an entirely new thing in C++0x, does not restrict only to return type of a function, and is a language feature.

- `declval`: Converts any type T to a reference type, making it possible to use member functions in decltype expressions without the need to go through constructors.
  - [link](http://en.cppreference.com/w/cpp/utility/declval)
  ```

  ```


### structured binding 
- https://skebanga.github.io/structured-bindings/
- decomposition이라고도 한다. 
- auto &&[p1,p2] = object;
- static reflection 이라고도 할 수 있다. 



### `constexpr` 
- [cppreference - constexpr specifier](http://en.cppreference.com/w/cpp/language/constexpr)
- 일반화된 상수 표현식(Generalized Constant Expression)
- 변수, 함수, 생성자에 대해 적용 가능
- runtime 뿐만 아니라 compile-time에도 수행 가능
- 제약 조건 
  - literal type에 관계되어야 한다. literal type의 조건은 까다롭다.(위의 link 참조) 


### [`Constant expressions'](http://en.cppreference.com/w/cpp/language/constant_expression)
- Defines an expression that can be evaluated at compile time.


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

## Part4. 
  - metafunction class
  - usage `metafunction_class::lambda<int>::type>`
  - definition 

```
struct metafunction_class
{
    template <typename T>
    struct lambda
    {
        using type = T;
    };
};
```


# Resources.

* tutorials
  - Open C++ hangout study
    - [videos](https://github.com/ghjang/ghjang.github.com/blob/master/_posts/2017-03-10-about-cpp-template-metaprogramming.md)
    - [발표 자료](https://github.com/ghjang/cpp_practical_tmp_study)

  - [C++ Template Note](https://wikidocs.net/book/54) : `template guide` 를 기반. 

* articles
  - [What Does Haskell Have to Do with C++?](https://bartoszmilewski.com/2009/10/21/what-does-haskell-have-to-do-with-c/) by Bartosz Milewski 
  - [Tiny Metaprogramming Library](http://ericniebler.com/2014/11/13/tiny-metaprogramming-library/) by Eric Niebler
  - [Simple C++11 metaprogramming part1](http://pdimov.com/cpp2/simple_cxx11_metaprogramming.html) by Peter Dimov
  - [Simple C++11 metaprogramming part2](http://pdimov.com/cpp2/simple_cxx11_metaprogramming_2.html)
* videos
  - [CppCon 2015: Louis Dionne “C++ Metaprogramming: A Paradigm Shift"](https://www.youtube.com/watch?v=cg1wOINjV9U)
  - [C++ Now 2016: Louis Dionne: Metaprogramming for dummies](https://www.youtube.com/watch?v=a1doqFAumCk&index=9&list=PL_AKIMJc4roU0F3w20Ac77YeOFyvFmaJD)
  - [C++ Now 2016: Louis Dionne: Metaprogramming for the brave](https://www.youtube.com/watch?v=UXwWXHrvTug&index=16&list=PL_AKIMJc4roU0F3w20Ac77YeOFyvFmaJD)


* books 
  - [c++ template metaprogramming](http://ultra.sdk.free.fr/misc/docs/Addison.Wesley.C++.Template.Metaprogramming.Concepts.Tools.and.Techniques.from.Boost.and.Beyond.pdf)
  - [practical c++ metaprogramming](https://ejz.ru/pdf/Practical%20C%2B%2B%20Metaprogramming.pdf)
  - [Modern C++ Design: Generic Programming and Design Patterns Applied](https://dzo.es/C-CPP/Addison.Wesley.Modern.C++%20Design%20Generic%20Programming%20and%20Design%20Patterns%20Applied.pdf)
  - [C++ Template The Complete Guide](http://ultra.sdk.free.fr/docs/DxO/C++%20Templates%20The%20Complete%20Guide.pdf)