## Installation

Install prerequisites.

###Linux

#### Using gcc
For Debian based systems (Ubuntu etc.):

    apt-get install cmake libgmp-dev g++

For RPM based systems (Fedora etc.):

    yum install cmake gmp-devel gcc-c++

Other systems

- g++ v4.6 or above
- CMake v2.8 or above
- GMP 5.0 or above with C++11 bindings

To install do

    cmake .
    make

#### Using clang

For Debian based systems (Ubuntu etc.):

    apt-get install cmake libgmp-dev clang

For RPM based systems (Fedora etc.):

    yum install cmake gmp-devel clang

Other systems

- clang v3.4 or above
- CMake v2.8 or above
- GMP 5.0 or above with C++11 bindings

To install do

    CC=clang CXX=clang++ cmake .
    make

###### Using libc++ and clang (Not supported yet)

To install with `libc++` follow the above instructions except for GMP

Install GMP with `libc++` (Only valid till https://github.com/sympy/symengine/issues/478 is resolved)

To install do

    CXXFLAGS="-std=libc++" CC=clang CXX=clang++ cmake .
    make

### OS X

#### With clang

With homebrew

    brew install cmake gmp

Without homebrew

- clang v3.4 or above
- CMake v2.8 or above
- GMP 5.0 or above with C++11 bindings

To install do

    cmake .
    make

#### With gcc

##### OS X 10.8 or below

With homebrew

    brew install gcc-4.8 cmake gmp

To install do

    CC=gcc-4.8 CXX=g++-4.8 cmake .
    make

##### OS X 10.9 or above

Follow above instructions and compile GMP v5.0 or above with C++ support (Until https://github.com/sympy/symengine/issues/478 is resolved)

### Windows

#### With MinGW (Not supported yet)

Add `mingw-get` to `PATH` and then

     mingw-get install mingw32-make mingw32-gmp

Install CMake v2.8 or above and put `cmake.exe` to `PATH`

To install do

     cmake -G "MinGW Makefiles" -DCOMMON_DIR=C:\MinGW -DBUILD_BENCHMARKS=no .
     mingw32-make

