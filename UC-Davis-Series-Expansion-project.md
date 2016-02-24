Team Members: [Charles Chen](https://github.com/chenchfort), [Iris Lui](https://github.com/irislq), [Matthew Luszczak](https://github.com/myluszczak), [James Stojic](https://github.com/StoicBronco) <br/>
Inputs received from [Ondřej Čertík](https://github.com/certik) and [Isuru Fernando](https://github.com/isuruf)

This is the current progress on the series expansion module, based on Ralf's ideas on [expression series expansion](https://github.com/symengine/symengine/wiki/expression-series-expansion). We are currently working on SymEngine implementation of UPSeriesPiranha with no additional dependencies (to modify series_generic.h to fit into series.h model). To do this, we decided to split into two teams to work on a univariate series implementation (Charles and Iris) and for a multivariate series implementation (Matthew and James). Because this is a senior design project, we also heavily document our plans, meetings and decisions [here](https://drive.google.com/open?id=0BwGTuKSjrBq-M3JoZmxKclJIUFU).

## Univariate Series
* From the following, we were deciding which would be best: <br/>
  * 1. Implement UnivariateSeries strictly exactly like UPSeriesPiranha without using the piranha library. <br/>
    * So far, we have already copied the functions from UPSeriesPiranha into UnivariateSeries to implement. If this decision is made then we would have to look line-by-line in UPSeriesPiranha's function to see how it does in order to conform to it. <br/>
  * 2. Implement with UPSeriesPiranha and Flint in mind without using piranha and flint libraries. <br/>
    * So far, we have not taken into account of Flint. There are a lot of functions in Flint are also in UPSeriesPiranha. But for those that aren't, should we also take care of them? <br/>
  * 3. Don't need to care about UPSeriesPiranha or Flint. Implement UnivariateSeries to make it work as long as no additional dependencies used. <br/>
    * So far our UnivariateSeries implements the functions in UPSeriesPiranha. Essentially what would happen here is that we simply ignore how UPSeriesPiranha implemented those functions, as long as we implement it correctly. We noticed that some functions that Ralph already wrote for UnivariateSeries are also in UPSeriesPiranha, so we can just use those. <br/>
* Eventually we decided option 3, since that would fulfill the requirements to implement a series class without dependencies from Piranha and Flint. <br/>
* We decided to create UnivariateExprPolynomial class that has overloaded operators +/-/* (not operator/, which we decided against since it’s not necessary) <br/>
  **Remarks** <br/>
  * Still does not handle Expression class coefficients because we use an RCP of UnivariatePolynomial, but based on Isuru’s suggestion we may need to create a new class that can use std::map<short, Expression> as our new dict_. 

## Multivariate Series
* Our current goal WRT to this branch is to get the MultivariatePolynomial object to compile. Once this occurs, we will write functions for performing addition, subtraction, negation, and multiplication, probably using the naive algorithms at first. After this we will write testers and benchmarks against which to compare future improvements.
* Once we have a working MultivariablePolynomial object, we will create a multivariate series object.