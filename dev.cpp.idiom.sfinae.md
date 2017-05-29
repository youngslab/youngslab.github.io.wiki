
# SFINAE (Substitution Failure Is Not An Error)


#### type sfinae


```cpp
struct struct_0 { using type = int; }; // type member

struct struct_1 {                   };

template <typename T, typename = typename T::type>
constexpr int type_sfinae_test(T t) { return 0; }

constexpr int type_sfinae_test(int i) { return 1; }
```

- `type_sfinae_test(struct_0{});` 함수를 호출 하게 되면 tempalte 함수가 호출 된다. 
- `type_sfinae_test(struct_1{});` 함수를 호출 하게 되면 compile error가 발생 한다. 
- `type_sfinae_test(0);` 함수를 호출 하게 되면 우선 template 함수가 먼저 matching되나 type member가 없음으로 탈락된다. 여기서 error를 발생 시키는 것이 아니라 다른 overloaded function에게 기회가 돌아간다. 이것이 sfinae 입니다.  

#### expression sfinae

- type X와 Y가 정의 되어 있고, X는 + operator가 정의 되어 있다. 
  ```
struct X { int x_; };
X operator + (X const& lhs, X const& rhs) { return { lhs.x_ + rhs.x_ }; }

struct Y { int y_; };
  ``` 

- 2개의 함수가 overlaoding되어 있다. 

  ```cpp
template <typename T>
auto expr_sfinae_test(T t0, T t1) -> decltype(t0 + t1) 
{ return t0 + t1; }

auto expr_sfinae_test(Y t0, Y t1) 
{ return t0; }
  ```


- `expr_sfinae_test(X{ 1 }, X{ 2 }).x_; // 3` 의 경우 X가 + operator가 정의되어 있음으로 template function이 선택.
- `expr_sfinae_test(Y{ 1 }, Y{ 2 }).y_; // 1` 의 경우 Y가 + operator없으나 error는 발생 하지 않고, perfect matching 되는 함수가 선택.
```

