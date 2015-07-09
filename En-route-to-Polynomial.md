**Design decisions and progress while writing the Polynomial** <br/>
(in chronological order) <br/>

Developed during GSoC 2015 under [Sumith](https://github.com/Sumith1896) and [Shivam](https://github.com/shivamvats)'s project. <br/>
Inputs received from [Ondřej Čertík](https://github.com/certik) and [Francesco Biscani](https://github.com/bluescarni). <br/>

* Planned to implement our own `hashtable` and `Integer` in SymEngine so as to have a fast Polynomial module, Piranha has both of it's own and  the speed that which we have to match. <br/>
* Sumith started work on `UnivariatePolynomial` class, got merged eventually. <br/>
  **Remarks** <br/>
  * Uses `std::map` instead of `std::unordered_map` (or even `piranha::hash_set`) which is why it is slow. <br/>
  * Supports only univariate polynomial, can be deprecated on multivariate is implemented. <br/>
  * `mul_poly` uses a very naive algorithm so does `eval` and `eval_bit`





