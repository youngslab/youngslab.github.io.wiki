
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


