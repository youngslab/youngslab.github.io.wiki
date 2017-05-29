

# pipeline

- [Pipable functions in C++14](http://pfultz2.com/blog/2014/09/05/pipable-functions/)
- [Functional pipeline in C++11](http://vitiy.info/functional-pipeline-in-c11/)
```
template<class T, class F>
auto operator|(T&& x, const F& f) -> decltype(f(std::forward<T>(x)))
{
    return f(std::forward<T>(x));
}
```