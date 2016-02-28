Team Members: [Charles Chen](https://github.com/chenchfort), [Iris Lui](https://github.com/irislq), [Matthew Luszczak](https://github.com/myluszczak), [James Stojic](https://github.com/StoicBronco) <br/>
Inputs received from [Shivam Vats](https://github.com/shivamvats), [Ondřej Čertík](https://github.com/certik) and [Isuru Fernando](https://github.com/isuruf)

This is the current progress on the series expansion module, based on Ralf's ideas on [expression series expansion](https://github.com/symengine/symengine/wiki/expression-series-expansion). We are currently working on SymEngine implementation of `UPSeriesPiranha` with no additional dependencies (to modify series_generic.h to fit into series.h model). To do this, we decided to split into two teams to work on a univariate series implementation (Charles and Iris) and for a multivariate series implementation (Matthew and James). Because this is a senior design project, we also heavily document our plans, meetings and decisions [here](https://drive.google.com/open?id=0BwGTuKSjrBq-M3JoZmxKclJIUFU).

For the pull requests:
* Univariate Series: [PR #810](https://github.com/symengine/symengine/pull/810)
* Multivariate Series: [PR #819](https://github.com/symengine/symengine/pull/819)

## Univariate Series
* From the following, we were deciding which would be best: <br/>
  * 1. Implement `UnivariateSeries` strictly exactly like `UPSeriesPiranha` without using the piranha library. <br/>
    * So far, we have already copied the functions from `UPSeriesPiranha` into `UnivariateSeries`` to implement. If this decision is made then we would have to look line-by-line in UPSeriesPiranha's function to see how it does in order to conform to it. <br/>
  * 2. Implement with `UPSeriesPiranha` and Flint in mind without using piranha and flint libraries. <br/>
    * So far, we have not taken into account of Flint. There are a lot of functions in Flint are also in `UPSeriesPiranha`. But for those that aren't, should we also take care of them? <br/>
  * 3. Don't need to care about `UPSeriesPiranha` or Flint. Implement `UnivariateSeries` to make it work as long as no additional dependencies used. <br/>
    * So far our `UnivariateSeries` implements the functions in `UPSeriesPiranha`. Essentially what would happen here is that we simply ignore how `UPSeriesPiranha` implemented those functions, as long as we implement it correctly. We noticed that some functions that Ralf already wrote for `UnivariateSeries` are also in `UPSeriesPiranha`, so we can just use those. <br/>
* Eventually we decided option 3, since that would fulfill the requirements to implement a series class without dependencies from Piranha and Flint. <br/>
  **Remarks**
  * To be able to implement option 3, again from Isuru's advice, we needed to have Coeff be `Expression` and Poly to be a Polynomial class that would take in `Expression` coefficients. 
* We decided to create `UnivariateExprPolynomial` class that has overloaded operators +/-/* (not operator/, which we decided against since it’s not necessary). <br/>
  **Design, Problems, and Solutions** <br/>
  * Still does not handle `Expression` class coefficients because we use an RCP of `UnivariatePolynomial`, but based on Isuru’s suggestion we may need to create a new class that can use `std::map<short, Expression>` as our new `dict_`. <br/>
  * This has been solved by implementing the new class as `UnivariatePolynomial` and renaming the old `UnivariatePolynomial` to `UnivariateIntPolynomial` (since it only takes in integer coefficients). `UnivariatePolynomial` now has a `dict_` of `map_uint_Expr` (defined in `dict.h`).<br/>
* `UnivariatePolynomial`'s functions need to be refactored to use `Expression` instead of integers. Many of them required a simple replacement from `map_uint_mpz` to `map_uint_Expr`, and so on. However, some need to be modified to use `Expression`'s `Basic` value.<br/>
  **Design, Problems, and Solutions** <br/>
  * `from_dict()` needed refactoring from just handling integer coefficients to `Expression` coefficients. We decided to separate how it handled integers and symbolic coefficients. For integers, it would handle the dictionary like in `UnivariateIntPolynomial` (this was put in its own if-statement). For symbols, we used to `mul` method to get the result. <br />
  * Other problems was with with `eval_bit` which we deleted, and how to implement it now that the coefficients can be integers or symbols. These are resolved in commit [5b6897b1](https://github.com/chenchfort/symengine/commit/5b6897b139714d354babe05c45fc18b7e77008c9). <br />
* We changed the `series_generic` constructors to use `UnivariateExprPolynomial` and `map_uint_Expr`. We also had to create helper functions `convert_map`, `convert_poly`, and `convert_vector` to reuse the original implementation in `SeriesBase`. <br />
* We started creating and implementing functions used in `series.h` to `series_generic`. Some such as `convert` and `as_dict` required simple changes, which others needed more complicated refactoring like `diff`. <br />
**Remarks**
  * Copied all trigonometric functions from `series_piranha` because it also uses `Expression` <br />
  * `UnivariateSeries::pow` has `pow_poly` from `UnivariateExprPolynomial` for polynomial multiplication <br />
  * Needed to add `add_uni_series`, `neg_uni_series`, `sub_uni_series`, and `mul_uni_series` (we took these out previously) <br />
* Other changes are also in the comments of PR #810<br />
* Some unfinished issues: `UnivariateExprPolynomial::get_basic` implementation, `UnivariateSeries::mul` does not do precision multiplication, `UnivariateSeries::integrate` has no been implemented. <br />

## Multivariate Series
Currently, we have created a MultivariatePolynomial object that can represent multivariable polynomials with integer coefficients, and have written functions for addition, negation, subtraction, and multiplication.  This Monday and Tuesday, James and I intend to write functions for the Precedence and StrPrinter classes to allow StrPrinter visitors to handle MultivariatePolynomials and to provide functions for adding, multiplying, or subtracting a MultivariatePolynomial and a UnivariatePolynomial, or two UnivariatePolynomials in different variables.  

After we’re satisfied with MultivariatePolynomial we’ll create a class that can store polynomials with arbitrary coefficients.  We’ll probably do this by implementing a polynomial object whose dictionary is an unordered_map from a vector of unsigned ints to a RCP to SymEngine::Expression.  We’ll then use that polynomial to make a series object.  The current SeriesBase object looks like it assumes that the series is in a single variable, so we may have to make another SeriesBase type object.