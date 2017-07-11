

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



```
template<typename F, typename T, typename... Args>  
auto curry_l(F&& f, T&& t, Args... args) {        
    return curry_l(curry_l(f,t), std::forward<Args>(args)...);
}

template<typename F, typename T>  
auto curry_l(F&& f, T&& t) {
    return [f, t](auto&&... args) {
        return f(t, std::forward<decltype(args)>(args)...);
    };
}

template<typename F, typename T, typename... Args>  
auto curry_r(F&& f, T&& t, Args... args) {        
    return curry_r(curry_r(f,t), std::forward<Args>(args)...);
}

template<typename F, typename T>  
auto curry_r(F&& f, T&& t) {
    return [f, t](auto&&... args) {
        return f(std::forward<decltype(args)>(args)..., t);
    };
}

template<typename F, typename... Fs>  
auto compose (F&& f, Fs&&... fs) {        
    return compose(f, compose(fs...));
}

template<typename F, typename G>  
auto compose (F&& f, G&& g) {        
    return [f, g](auto&&... args){
        auto&& intermediate = f(std::forward<decltype(args)>(args)...);
        return g(intermediate); 
    };
}

template<class T, class F>
auto operator | (T&& x, const F& f) 
    -> decltype (f (std::forward<T> (x))) {
    return f (std::forward<T> (x));
}

```