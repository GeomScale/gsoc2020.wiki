## Overview  

The fast growth of asset management industry during the past few decades has highlighted the analysis of portfolio performance as an important aspect of modern finance. The main approaches for the score of a portfolio (e.g. Sortino ratio) suffer from various drawbacks. One of these is the identification of benchmark portfolios, while the formation of such portfolios remains controversial. Moreover, they suffer from significant estimation errors, which prevent any performance comparison to be significant.

This project intends to provide efficient computations for the analysis of the  the distribution of portfolios’ returns, based on a new cross sectional score. The cross sectional score of a portfolio defined as the percentage of portfolios that a given allocation has outperformed. It will provide efficient implementations to compute exactly portfolios’ returns CDF and its PDF as well as the k-th moment of its distribution. Moreover, the same tools but for approximate computations are going to be implemented for the distribution of portfolios' volatility. 

Last, this project aim to extend the functionality and efficiency of `volesti` to compute copulas as the joint distribution of return and volatility of portfolios in a given period of time. It is going to implement the framework presented in <> based on uniform sampling from the simplex, to detect financial crises in big stock markets.

## Related work  

In practice, the performance of a portfolio manager, over a given period, is usually measured as the ratio of his "excess" return over a risk measure based on Sharpe-like ratios proposed in the 1960’s. Such measures of performance are implemented in the R package `Stock Market Analysis`. Moreover, `volesti`  contains the computation of the new cross sectional score, but no computations for the portfolios' return or volatility distribution. The current version of `volesti` also provides computations for the copula as the return-volatility joint distribution but the efficiency can be improved significantly.

## Details of your coding project  

The coding can be split in two parts. During part A the student will implement the functions to compute the CDF, PDF and k-th moment of the portfolios' return and volatility distributions.  Part A consists of the 2/3 of the total time of the coding period. During part B  the student will improve the functionality of `volesti` for the copulas' computations.
The code will be in C++ with R interfaces using `Rcpp`, following volesti structure. Basic documentation for the R version is required.

## Expected impact  

This project will provide the first (open source) software for the computation of very important aspects on portfolios' return and volatility distribution. Moreover, it will extend `volesti` in a crucial way by providing a complete framework to detect financial crises or other extreme phenomena in stock markets. Last, these implementations will be a crucial contribution towards an open source software for efficient construction of portfolios.

## Mentors  

- [Apostolos Chalkis](https://tolischal.github.io) <tolis.chal at gmail.com> is a PhD student in Computer Science. His research focuses on mathematical computing, optimization and computational finance. He has previous experience in GSoC 2018 and 2019 as a student under Org. `R-project`, implementing state-of-the-art algorithms for sampling from high dimensional multivariate distributions. He is one of the authors of `volesti`.
- [Vissarion Fisikopoulos](https://vissarion.github.io) <vissarion.fisikopoulos at gmail.com> is an expert in mathematical software, computational geometry and optimization, and has previous GSOC mentoring experience with Boost C++ libraries (2016-2019) and the R-project (2017-2019).
- [Elias Tsigaridas](https://www-polsys.lip6.fr/~elias) <elias.tsigaridas at inria.fr> is an expert in computational nonlinear algebra and geometry with experience in mathematical software. He has contributed to the implementation, in C and C++, of several solving algorithms for various open source computer algebra libraries and has previous GSOC mentoring experience with the R-project (2019).

Students, please contact both mentors below after completing at least one of the tests below.

## Tests  

Students, please do one or more of the following tests before contacting the mentors above.

For both tests use the public data at  Use the public data at https://stanford.edu/class/ee103/data/returns.txt.

- Basic: Fit a Normal distribution on the assets' return of the given link. Write an R script which samples a) a random portfolio uniformly from the unit simplex, b) a vector of assets' returns from the Normal distribution you obtained and computes the score of a portfolio using `volesti`'s functions (i.e. sample_points() and SliceOfSimplex()).

- Advanced: Use `volesti` to compute and plot return-volatility copulas, on the given assets' returns, for the two following periods of time, a) 07/03/2007 − 31/05/2007 and b) 18/12/2008−13/03/2009. For the plots R library `plotly` is recommended. Comment on the results in few words.

For the basic test use the paper [1] and for the advanced test the paper [2].

[1] L. Cales, A. Chalkis, and I. Z. Emiris. On the cross-sectional distribution of portfolio returns.  Technical report, INRIA, 2019, https://ec.europa.eu/jrc/en/publication/cross-sectional-distribution-portfolios-returns

[2] Calès, L., Chalkis, A., Emiris, I. Z., and Fisikopoulos, V. Practical volume computation of structured convex bodies, and an application to modeling portfolio dependencies and financial crises. Proc. Intern. Symp. Computational
Geometry (SoCG), 2018, https://arxiv.org/abs/1803.05861

Students, please post a link to your test results here.

EXAMPLE STUDENT 1 NAME, LINK TO GITHUB PROFILE, LINK TO TEST RESULTS.