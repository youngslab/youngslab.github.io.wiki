

```
template<typename T> struct has_resize {
  template<typename U> static char check(decltype(declval<U>().resize(0))*);
  template<typename U> static short check(...);
  static constexpr bool value = sizeof(check<T>(nullptr)) == sizeof(char);
};
```