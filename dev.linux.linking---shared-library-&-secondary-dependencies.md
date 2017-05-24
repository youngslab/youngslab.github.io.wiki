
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
> readelf -d libbar.so                                                                                                                                                               
Dynamic section at offset 0xe48 contains 21 entries:
  Tag        Type                         Name/Value
 0x000000000000000e (SONAME)             Library soname: [libbar.so]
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


## Summary
1. Loader vs. Linker : shared library가 build 되고, executable에 link되고, 실행 될때 load되는지 확인할 수 있었다. 
2. Secondary Dependencies 
   - static lib : 무조건 secondary dep을 모두 명시해 놔야 한다. 
   - shared lib : 




# References 
- [Better understanding Linux secondary dependencies solving with examples](http://www.kaizou.org/2015/01/linux-libraries/) : 첫 부분에 library의 link, load 개념을 설명 하고 후반부에 secondary dependency를 설명 한다. 
- [CMake RPATH handling](https://cmake.org/Wiki/CMake_RPATH_handling)
