#Implementing Solvers Module(and Sets Module en route) in SymEngine

##Personal Details

**Name**: Akash Trehan<br/>
**University**: [Indian Institute of Technology, Bombay](http://www.iitb.ac.in)<br/>
**Email**: akash.trehan123@gmail.com<br/>
**Github**: [CodeMaxx](https://github.com/CodeMaxx)<br/>
**Blog**: TODO<br/>
**Time-zone**: UTC+5:30

##Personal background

I am a first year B.Tech. undergraduate at [Indian Institute of Technology, Bombay](http://www.iitb.ac.in). I am pursuing **Computer Science and Engineering** as my Major. I love coding and have a keen interest in Mathematics and Theoretical Physics. I have taken following courses in these three subjects in my first year - Computer Programming and Utilisation,Introduction to Computer Science, Abstractions and Paradigms for Programming, Programming Paradigms Laboratory, Calculus, Linear Algebra, Differential equations, Quantum Mechanics and Application ,and Electricity and Magnetism. I also have knowledge about Algorithms and Data Structures. Other than this I like tinkering with electronic circuits and making small robotic vehicles.

#Programming Details

##Platform and Text Editor Used
I use both **Mac OS X** and **Ubuntu 14.04 LTS** as my work machines. I use **Sublime Text 3** as my primary text editor because of its functionality, user-friendly nature and the useful packages which can be installed on it.I have been using git and Github since quite some time and I am well acquainted with how to use them for version control.

##Programming Experience
I have been using C and C++ since the past one year and python since past 4 months. Apart from these I also do web programming so I have used Javascript,PHP with SQL for databases.I contribute to mozilla's open source project 'wptview' which is a web app for displaying results of web-platform-tests.While working with SymEngine I also learn about 'cmake' and 'CMake files' - how to create them and how they function to create 'Makefiles'.

Among these I'm most comfortable with C++ and use it in most of my projects. I developed a game of Checkers with a basic level of Artificial Intelligence for one player game, using C++ for my class project.

#Contributions to SymEngine

I was introduced to SymEngine in mid-December 2015 and I have been contributing ever since. A list of my contributions is as follows:

1.[PR #678](https://github.com/symengine/symengine/pull/678)(**Merged**) - Wrote a python script to check for the presence of Trailing Whitespace in the code during continuous integration in Travis.

2.[PR #715](https://github.com/symengine/symengine/pull/715)(**Merged**) - Moved dependencies(Catch and Teuchos) to utilities directory so that all the dependencies are together in a single subfolder.

3.[PR #727](https://github.com/symengine/symengine/pull/727)(**Merged**) - Added an additional compiling test for Travis with the latest gcc and g++ compiler(version 5.2 for both when I did this) so that new warnings coming up from these can be fixed.

4.[PR #736](https://github.com/symengine/symengine/pull/736)(**Unmerged**) - Adds two new functions, one for finding quadratic residues and second for checking if a number is a quadratic residue of another .Added tests for both. Also fixed variable names in another function which were causing ambiguity. This led to an issue for checking Intger overflows.

4.[PR #758](https://github.com/symengine/symengine/pull/758)(**Merged**) - Removed some redundant code left by another Developer's PR.

5.[PR #761](https://github.com/symengine/symengine/pull/761)(**Merged**) - Fixed a bug in `eval_mpfr.cpp` and `eval_mpc.cpp` and added Tests for the same.

6.[PR #767](https://github.com/symengine/symengine/pull/767)(**Merged**) - Code for Whitespace Check shifted to the end of Travis file so that other more important errors are handled before the program exits due to trailing  whitespaces.

7.[PR #792](https://github.com/symengine/symengine/pull/792)(**Merged**) - Added complete functionality for functions `sech`, `csch` and `acsch` and their derivatives, printing and tests.

8.[PR #795](https://github.com/symengine/symengine/pull/795)(**Closed**) - This meant to prevent the use of 'Arb' when the user disables 'Flint'. It was closed since the discussion proved the Issue to be Invalid.

9.[PR #807](https://github.com/symengine/symengine/pull/736)(**Merged**) - Improved and fixed functions of `Polygamma` class and added tests for the same.

10.[PR #815](https://github.com/symengine/symengine/pull/815)(**Unmerged**) - Add a cmake switch to prevent `Catch` from catching exceptions so that stacktraces can be obtained from `Teuchos`.

11.[PR #835](https://github.com/symengine/symengine/pull/835)(**Unmerged**) - Improves the `abs` functions so that it can handle `Complex` and  also `abs(x-y)` is treated as equal to `abs(y-x)`
