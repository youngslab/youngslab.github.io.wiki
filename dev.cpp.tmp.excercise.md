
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

### 4.

```cpp
void cpp_print(std::string s) { 
  if (s.find("%d") != string::npos) 
    throw runtime_error("err: lack parameters");
  std::cout << s;
}


template<typename X, typename ... Xs> 
void cpp_print(std::string s, X x, Xs ... args) {
  auto pos = s.find("%d");
  if (pos == string::npos) 
    throw runtime_error("err: more parameters");
  std::cout << x;
  cpp_print(s.substr(pos+2), args...);
}
```


### element_type metafunction
  - specialization을 할 때 혹시 template template parameter로 할 수 있는가? YES. 
  - stl내의 container를 template으로 받는 경우 allocator까지 고려해야 한다. 
```cpp
template<typename T>
struct element_type; 

template<template<typename, typename> class Container, typename Element>
struct element_type<Container<Element, std::allocator<Element>>> 
{
    using type = Element;
};


int main() {    
    std::vector<int> x {1};
    using elm = element_type<std::vector<int>>::type;
    std::cout << typeid(elm).name() << std::endl;
    return -1;
}
```
