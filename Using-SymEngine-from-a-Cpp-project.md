### Another CMake project

To use SymEngine from another CMake project include the following in your`CMakeLists.txt` file

    find_package(SymEngine 0.1.0 CONFIG)

You can give the path to the SymEngine installation directory if it was installed to a non standard location by,

    find_package(SymEngine 0.1.0 CONFIG PATHS /path/to/install/dir/lib/cmake/symengine)

Alternatively, you can give the path to the build directory.

    find_package(SymEngine 0.1.0 CONFIG PATHS /path/to/build/dir)

An example project would be,
```
cmake_minimum_required(VERSION 2.8)
find_package(symengine 0.1.0 CONFIG)
set(CMAKE_CXX_FLAGS_RELEASE ${CMAKE_CXX_FLAGS_RELEASE} "-std=c++0x")

include_directories(${SYMENGINE_INCLUDE_DIRS})
add_executable(example main.cpp)
target_link_libraries(example ${SYMENGINE_LIBRARIES})
```

More options are [here](https://github.com/sympy/symengine/blob/master/cmake/SymEngineConfig.cmake.in)

### Non CMake projects

You can get the include flags and link flags needed for SymEngine using the command line CMake.

```
compile_flags=`cmake --find-package -DNAME=SymEngine -DCOMPILER_ID=GNU -DLANGUAGE=CXX -DMODE=COMPILE`
link_flags=`cmake --find-package -DNAME=SymEngine -DCOMPILER_ID=GNU -DLANGUAGE=CXX -DMODE=LINK`

g++ $compile_flags main.cpp $link_flags
```