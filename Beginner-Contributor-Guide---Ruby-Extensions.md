# Beginner Contributor Guide - Ruby Extensions
To participate in developing ruby wrappers, you need to know basic C (for the c wrappers and Ruby C API) and basic Ruby (for writing the tests). You can also contribute if you don't have the knowledge of Ruby or Ruby C API. You should have a look at the [*Beginner Contributor Guide for C wrappers*](https://github.com/sympy/symengine/wiki/Beginner-Contributor-Guide---C-Wrappers). We don't expect you to know the Ruby C API, for that you can always refer to the set of [resources](#ruby-c-api-resources) given below. I will explain in detail what you need to keep in mind while developing the Ruby wrappers (this will be specific to this project).

The general workflow while developing Ruby wrappers is as follows
 1. Wrap the feature/functions in C
 1. Write the tests for the c wrappers
 1. Write expected tests in Ruby with RSpec, specifying how do you want the feature/method to behave
 1. Write the source for the wrappers in Ruby C API/MRI, and make the tests pass.

The first two steps can be skipped if the C wrappers for that feature have already been developed and tested.

## Background
Writing all the background knowledge here will be difficult. I strongly suggest to go through the [README.EXT](http://docs.ruby-lang.org/en/2.1.0/README_EXT.html) at least once before you proceed further. [The Definitive Guide to Ruby's C API](http://silverhammermba.github.io/emberb/c/) is also a nice place to learn from, after you have got a hang of it. Don't try to memorise the functions but rather see how the objects are handled, basically the life cycle of an object in Ruby C API.

## Implementation
We have the `SymEngine` module at the top level. And the classes are a part of it.

## Ruby C API Resources
- [The Definitive Guide to Ruby's C API](https://silverhammermba.github.io/emberb/c/)
- [README.EXT](http://docs.ruby-lang.org/en/2.1.0/README_EXT.html)
