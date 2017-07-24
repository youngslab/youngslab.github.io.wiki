

## Cross compile for YOCTO

* [how to generate a toolchain file of yocto](https://stackoverflow.com/questions/41964891/yocto-sdk-with-cmake-toolchain-file)



## article - [Idio[ma]tic Cmake](https://asmbits.blogspot.com/2017/06/idiomatic-cmake.html)

* Summary : APPEND vs. APPEND_STRING 
* list는 semicolon으로 구분되어 있는 string 과 같다
  - `set(SOMETHING A B)` 와 `set(SOMETHING "A;B")`은 같음. 
* APPEND는 list로(즉 세미콜론이 추가 됨) APPEND_STRING은 RAW한 string을 추가 한다. 


## Tutorial - [Learn CMake's Scripting Language in 15 Minutes](http://preshing.com/20170522/learn-cmakes-scripting-language-in-15-minutes/)

- if / while / 
- Commands
- Functions
- "Target" has "Properties"



## Templates.

``` cmake
CMAKE_MINIMUM_REQUIRED (VERSION 2.6)

# project configurations. 
project(mediabrowser)

# compile falgs. 
set (CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -std=c++14")

# output directories.
set(CMAKE_ARCHIVE_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/lib)
set(CMAKE_LIBRARY_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/lib)
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin)

add_subdirectory (mediabrowser)
```

# Cross Compile using cmake 

http://www.vtk.org/Wiki/CMake_Cross_Compiling#Setting_up_the_system_and_toolchain
CMAKE_C_COMPILER.. Etc. 이런 것들을 setting한 .cmake 파일 들을 만들어 놓고. 아래 와 같이 빌드하면.. 

cmake -DCMAKE_TOOLCHAIN_FILE=~/Toolchain-eldk-ppc74xx.cmake .


# [variables](https://cmake.org/Wiki/CMake_Useful_Variables/Logging_Useful_Variables)
  - CMAKE_CURRENT_BINARY_DIR

# define preprocessor
  - `target_compile_definitions(my_target PRIVATE FOO=1 BAR=1)`
   