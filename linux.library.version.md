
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
  SOVERSION ${XXX_VERSION})

message(STATUS "Version : ${XXX_VERSION}")
```

> SOVERSION: What version number is this target.

> For shared libraries VERSION and SOVERSION can be used to specify the build version and api version respectively. When building or installing appropriate symlinks are created if the platform supports symlinks and the linker supports so-names. If only one of both is specified the missing is assumed to have the same version number. For shared libraries and executables on Windows the VERSION attribute is parsed to extract a "major.minor" version number. These numbers are used as the image version of the binary. [link](https://cmake.org/cmake/help/v2.8.8/cmake.html#command:set_target_properties)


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
