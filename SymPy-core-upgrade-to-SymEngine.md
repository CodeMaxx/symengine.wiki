One of the goals of SymEngine is to provide a backend for SymPy. This page describes a detailed plan how to make that happen.

## Challenges

* SymPy core is reasonably isolated, but sometimes it calls into the rest of sympy.
* The C++ SymEngine has a little bit different design, where the class hierarchy does not have many methods, and all symbolic algorithms are implemented as non-member functions, which allows to decouple and isolate the symbolic algorithms. The Python wrappers should then follow this design, and not necessarily be compatible with SymPy.

## Plan

1. Determine what SymPy classes and files belong to the core.

2. Create an `old_core_api.py` module, which will define the API to the core, the implementation will just import things from the current core, like this:
   ```
from sympy.core import Add, Mul, Integer, ...
```
   All client code (that is, the rest of SymPy that uses the core) will import things from this file, e.g.:
   ```
from sympy.core import Add
```
will be changed to
   ```
from sympy.old_core_api import Add
```