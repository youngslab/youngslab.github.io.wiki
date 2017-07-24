
* soname abi backward-compatible : minor version increase
* soname abi backward-incompatible : major version increase
* references 
  - [How to do versioning of a shared library in Linux?](https://stackoverflow.com/a/7553344/6537196)

# Cmake

```cmake
# setup soversion
set(XXX_VERSION_MAJOR 0)
set(XXX_VERSION_MINOR 1)
set(XXX_VERSION_PATCH 1)
set(XXX_VERSION 
   "${XXX_VERSION_MAJOR}"
  ".${XXX_VERSION_MINOR}"
  ".${XXX_VERSION_PATCH}")

string(REPLACE ";" "" 
  XXX_VERSION 
  "${XXX_VERSION}")

set_target_properties(XXX PROPERTIES 
  VERSION ${XXX_VERSION}
  SONAME ${XXX_VERSION})

message(STATUS "Version : ${XXX_VERSION}")
```



* [CMake: How to split strings across multiple lines?)](https://stackoverflow.com/questions/7637539/cmake-how-to-split-strings-across-multiple-lines)
  - 3.0 above
```cmake
string(CONCAT MYPROJ_VERSION_LIST "${MYPROJ_VERSION_MAJOR}"
                                  ".${MYPROJ_VERSION_MINOR}"
                                  ".${MYPROJ_VERSION_PATCH}"
                                  "-${MYPROJ_VERSION_EXTRA}")
```
  - older than 2.8
  ```cmake
set(MYPROJ_VERSION_LIST "${MYPROJ_VERSION_MAJOR}"
                        ".${MYPROJ_VERSION_MINOR}"
                        ".${MYPROJ_VERSION_PATCH}"
                        "-${MYPROJ_VERSION_EXTRA}")
string(REPLACE ";" "" MYPROJ_VERSION "${MYPROJ_VERSION_LIST}") # 1;2;3; 
  ```
