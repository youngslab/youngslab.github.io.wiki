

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

