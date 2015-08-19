# Beginner Contributor Guide - Ruby Extensions
To participate in developing ruby wrappers, you need to know basic C (for the c wrappers and Ruby C API) and basic Ruby (for writing the tests). You can also contribute if you don't have the knowledge of Ruby or Ruby C API. You should have a look at the *Beginner Contributor Guide for C wrappers*. We don't expect you to know the Ruby C API, for that you can always refer to the set of [resources](#ruby-c-api-resources) given below. I will explain in detail what you need to keep in mind while developing the Ruby wrappers (this will be specific to this project).

The general workflow while developing Ruby wrappers is as follows
- Wrap the feature/functions in C
- Write the tests for the c wrappers
- Write expected tests in Ruby with RSpec, specifying how do you want the feature/method to behave
- Write the source for the wrappers in Ruby C API/MRI, and make the tests pass.

## Ruby C API Resources
- [The Definitive Guide to Ruby's C API](https://silverhammermba.github.io/emberb/c/)
- [README.EXT](http://docs.ruby-lang.org/en/2.1.0/README_EXT.html)
