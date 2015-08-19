# Beginner Contributor Guide - C Wrappers

Wrapping the features of SymEngine is a two step approach:
  1. Wrapping any data structures the feature depends on, in C.
  1. Writing an interface function that calls the corresponding C++ function internally.

## Current Implementation
Our current implementation has all the interface functions in the header file. The header file uses C only. Whereas the implementation is in the source file that uses only C++. You can and should use the options given by C++11 in cpp file, if that is any advantageous in terms of readibility or performance.

The function declarations (in C) go to the header file ([cwrapper.h](https://github.com/sympy/symengine/blob/master/symengine/cwrapper.h)) and the function definitions or any implementations that use C++, go inside the `extern "C"{ }` block in the cpp file([cwrapper.cpp](https://github.com/sympy/symengine/blob/master/symengine/cwrapper.cpp)). The extern block ensures that function name won't be changed (see name mangling) by C++ compilers and hence C code can link to it, i.e. can be used from C. Since it is compiled by a C++ compiler, we can use C++ inside it.