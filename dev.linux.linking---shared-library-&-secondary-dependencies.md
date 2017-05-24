
## Experiments

* libfoo

```
> readelf -d libfoo.so                                                                                                                                                               
Dynamic section at offset 0xdf8 contains 26 entries:
  Tag        Type                         Name/Value
 0x0000000000000001 (NEEDED)             Shared library: [libstdc++.so.6]
 0x0000000000000001 (NEEDED)             Shared library: [libgcc_s.so.1]
 0x000000000000000e (SONAME)             Library soname: [libfoo.so]
```

* libbar

```
> readelf -d libbar.so                                                                                                                                                               Dynamic section at offset 0xe28 contains 23 entries:
  Tag        Type                         Name/Value
 0x0000000000000001 (NEEDED)             Shared library: [libfoo.so]
 0x000000000000000e (SONAME)             Library soname: [libbar.so]
 0x000000000000000f (RPATH)              Library rpath: [/xxx/shared_lib_link_info/build]
```

* app

```
> readelf -d app                                                                                                                                                                     
Dynamic section at offset 0x1dd8 contains 29 entries:
  Tag        Type                         Name/Value
 0x0000000000000001 (NEEDED)             Shared library: [libbar.so]
 0x0000000000000001 (NEEDED)             Shared library: [libfoo.so]
 0x0000000000000001 (NEEDED)             Shared library: [libstdc++.so.6]
 0x0000000000000001 (NEEDED)             Shared library: [libgcc_s.so.1]
 0x0000000000000001 (NEEDED)             Shared library: [libc.so.6]
 0x000000000000000f (RPATH)              Library rpath: [xxx/shared_lib_link_info/build]
```


```cmake
add_library (foo SHARED foo.cpp)
add_library (bar SHARED bar.cpp ) #include <foo.h>
add_executable (app main.cpp) #include <bar.h>
target_link_libraries (app bar foo) # 'secondary dependencies'
```
## linking
  - ld.so 
  - linker는 symbol을 mapping해 준다. 
  - elf format 중 `NEED` entry를 찾아준다. 
  - shared lib을 build 할 때는 undefined가 있더라도 error를 발생 시키지 않는다. (--no-undefined)
  - 아래 순서에 따라 다른 lib을 찾는 다. 
     1. RPATH 
     2. LD_LIBRARY_PATH : env var
     3. RUNPATH 
     4. /etc/ld.so.conf : linker option
     5. builtin directories(/lib, /usr/lib, etc)
       * 참고 : linker에 대한 directory 우선 순위는 조금씩 다르게 설명 되어 있음. 

## loading
  - elf binary foramt이 실행 될 때. 
  - /lib/ld-linux.so.X
  - elf에 NEED entry에 SONAME이 적혀 있다. (위의 실험에서 확인해 볼 것) 

## library name and version.
  - major version은 ABI가 변경되면 증가 해야 한다. 
  - real name : ex) libfoo.so.1.2.3 
  - so name   : ex) libfoo.so.1 -> libfoo.so.1.2.3 (used by loader)
  - linker name : ex) libfoo.so -> libfoo.so.1.2.3 (used by linker)

## Secondary Dependencies. 

위의 실험 예에서 처럼 다음과 같은 dependency가 있다고 가정해 보자. 
- app -> bar -> foo. 
- app은 foo에 대해 모른다. 

1) bar가 static lib 일 경우.
- static lib은 archives일 뿐이다. 아무런 외부 dependency의 정보를 갖고 있지 않는다. 따라서 app을 통해 dependency정보를 표시해 주어야 한다. 

2) bar가 shared lib 일 경우.
- bar가 build time에 header만 갖고 build가 되게 되면 NEEDED 에 foo를 알 수 없다. (build error 없음, --no-undefined ..) 
  : explicit 하게 명시해 주어야 한다. (overlinking -> foo의 version이 변경되면 app에 build가 다시 되어야 할 수 있다.)
- bar가 build time에 foo 와 link되면 NEEEDE에 foo의 SONAME을 갖는다. 
- 결국 문제는 중간 shared lib에 dependency를 명시적으로 표현 하지 않은 상태로 build하게 되면 아무런 정보가 없기 때문에 app에서 overlinking을 시도해야 하는 문제가 발생한다. 

```
compile : g++ -shared -o libbar.so -fPIC bar.cpp

> readelf -d libbar.so
Dynamic section at offset 0xe58 contains 20 entries:
  Tag        Type                         Name/Value
```

```
compile : g++ -shared -o libbar.so -fPIC bar.cpp -Wl,--no-undefined -lfoo
> readelf -d libbar.so
Dynamic section at offset 0xe48 contains 21 entries:
  Tag        Type                         Name/Value
 0x0000000000000001 (NEEDED)             Shared library: [libfoo.so]
```









## Oerlinking. 
- foo <- bar <- app 이 있는데 bar의 elf에 foo 정보가 없으면 app build시 foo 명시적으로 link해 주어야 하는데 이것을 overlinking이라 한다. 
- 이에 대한 문제가 있는데 bar 가 foo의 update 된 버전을 원하는 경우 bar를 통해 update된 foo를 명시할 수 없기 때문에 app을 rebuild하여 foo의 새로운 버전을 link해 주어야 한다. (elf에 NEEDED entry에는 SONAME이 명시되는데 이때 major version이 나타난다.) 






## Summary
1. Loader vs. Linker : shared library가 build 되고, executable에 link되고, 실행 될때 load되는지 확인할 수 있었다. 
2. Secondary Dependencies : 가운데 끼인 shared lib에 undefined symbol이 있지 않도록 한다. 




# References 
- [Better understanding Linux secondary dependencies solving with examples](http://www.kaizou.org/2015/01/linux-libraries/) : 첫 부분에 library의 link, load 개념을 설명 하고 후반부에 secondary dependency를 설명 한다. 
- [CMake RPATH handling](https://cmake.org/Wiki/CMake_RPATH_handling)
