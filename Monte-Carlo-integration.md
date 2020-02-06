## Background

[Integration](https://en.wikipedia.org/wiki/Integral) is a fundamental problem in mathematics and computer science with many applications that span the whole spectrum of sciences and engineering. It appears, for example, in problems in statistics, biology, and economics, to name a few concrete application areas. 

## Related work

Related software package exist starting from [SI](https://CRAN.R-project.org/package=SI) and [cubature]( https://CRAN.R-project.org/package=cubature) R packages  to C++ package [latte-integrale](https://www.math.ucdavis.edu/~latte/software.php). The first can scale to high dimensions but are limited to cubical domains (i.e. high-dimensional cubes) while the later is for more general convex domains (i.e. polytopes). Since [latte-integrale](https://www.math.ucdavis.edu/~latte/software.php) is exact it cannot scale to high-dimensions (typically more than 15 dimensions). Therefore there is a need for efficient software that scales to high-dimensions for general convex domains.  

## Details of your coding project

[VolEsti](https://github.com/GeomScale/volume_approximation) is a C++ package with an R interface that performs efficient high dimensional sampling and volume computation. It supports a variety of convex polytope representations and scales to high (i.e., a few hundred) dimensions. 

The main purpose of this project is to extent VolEsti’s functionality to handle multi-dimensional integrals. We propose the split the project in the following parts:

* [Simple MC integration](https://en.wikipedia.org/wiki/Monte_Carlo_integration)
* Implement a [more advanced](https://www.cc.gatech.edu/~vempala/acg/www/www/papers/integration.pdf) MC integration algorithm. 
* Check-compare or implement well known MC integration algorithms e.g. [MISER](https://en.wikipedia.org/wiki/Monte_Carlo_integration#MISER_Monte_Carlo), [VEGAS](https://en.wikipedia.org/wiki/VEGAS_algorithm)
* Examine possible integrations with [stan](https://mc-stan.org) a state-of-the-art  platform for statistical modelling and high-performance statistical computation.
* Applications to [weighted model integration](https://pedrozudo.github.io/docs/aaai19/WMI_via_KC_AAAI_2019.pdf)
* Write tests and documentation

## Expected impact

**GeomScale** will enrich their portfolio of packages by adding support to multi-dimensional integration. Scientific communities will benefit from the use of this package. For example [researchers](https://arxiv.org/abs/2001.04566) in artificial intelligence have used a home-brew simple versions of the above algorithms for weighted model integration.  

## Students

Students should have a solid background in C++, algorithms and linear algebra. Knowledge of computational geometry, machine learning or statistical computing will be a plus.

## Mentors

Students, please contact mentors below after completing at least one
of the tests below.

- [Vissarion Fisikopoulos](https://vissarion.github.io) <vissarion.fisikopoulos at gmail.com> is an international expert in mathematical software, computational geometry and optimization, and has previous GSOC mentoring experience with Boost C++ libraries (2016-2017) and the R-project (2017).

- [Pedro Zuidberg Dos Martires](https://pedrozudo.github.io) <pedro.zuidbergdosmartires at cs.kuleuven.be> is an expert in probabilistic logic programming, knowledge compilation, symbolic inference and deep Bayesian modeling and contributor to various open source projects (`volesti` included).

- [Samuel Kolb](https://www.kuleuven.be/wieiswie/en/person/00092538) <first name [dot] second name [at] kuleuven [dot] be> is a postdoctoral researcher who specializes in constraint learning and mixed discrete-continuous (hybrid) probabilistic inference for constrained densities.  He co-developed several open source software packages in these fields, including a framework for hybrid probabilistic inference solvers.

## Tests

Students, please do one or more of the following tests before contacting the mentors above.

- Easy: compile and run VolEsti. Solve this issue https://github.com/GeomScale/volume_approximation/issues/8 Use the R extension to visualize sampling in a polytope.
- Medium: implement the Dikin walk http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.153.7868&rep=rep1&type=pdf 
Extent hit-and-run to sample from the boundary of the polytope.
- Hard: add support to VolEsti to compute volumes for lower dimensional polytopes, e.g., a segment in the 3-dimensional space (for projects 1,2)
Implement the optimization algorithm from www.optimization-online.org/DB_FILE/2008/12/2161.pdf (for project 3)


## Solutions of tests

Students, please post a link to your test results here.  

