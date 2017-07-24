
# Cmake

* [how to version a shared library using cmake?]
  - 


* [CMake: How to split strings across multiple lines?)](https://stackoverflow.com/questions/7637539/cmake-how-to-split-strings-across-multiple-lines)

  - 3.0 above
```cmake
string(CONCAT MYPROJ_VERSION_LIST "${MYPROJ_VERSION_MAJOR}"
                                  ".${MYPROJ_VERSION_MINOR}"
                                  ".${MYPROJ_VERSION_PATCH}"
                                  "-${MYPROJ_VERSION_EXTRA}")
```
  - older than 2.8
  ```
string(REPLACE ";" "" MYPROJ_VERSION "${MYPROJ_VERSION_LIST}")

  ```
