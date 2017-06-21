
* resize() 함수를 type에서 확인 하는 metafunction. 
* 일반화 -> member function을 확인하는 metafunction ? [link](https://stackoverflow.com/questions/257288/is-it-possible-to-write-a-template-to-check-for-a-functions-existence?answertab=oldest#tab-top)
  * 아래에서 핵심은.. 인자로 포인터를 만들어 주는 것이다.. 
```cpp
template<typename T> struct has_resize {
  template<typename U> static char check(decltype(declval<U>().resize(0))*);
  template<typename U> static short check(...);
  static constexpr bool value = sizeof(check<T>(nullptr)) == sizeof(char);
};
```