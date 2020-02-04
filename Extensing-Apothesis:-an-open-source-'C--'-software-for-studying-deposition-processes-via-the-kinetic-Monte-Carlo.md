## Overview 

[Apothesis](https://github.com/nixeimar/Apothesis) is a kinetic Monte Carlo software for deposition processes.

## Related work

Currently there is no generalized kinetic Monte Carlo (KMC) software for deposition processes. Open source software based on the kMC method do exit for handling surface processes such as SPPARKS 2016, Zakros 2016 and KMCLib 2014. However, these codes are focused on catalysis and do not take into account the development of film morphology - a central feature of deposition processes - or refer to material destruction (MMonCa 2016). There are also software that take into account the film development (NASCAAM 2016) but they are very simplistic and cannot be used for complex processes such as the ones that modern technologies demand. These are the drawbacks and limitations that Apothesis tries to overcome by being the first generalized deposition oriented software based on KMC. 

## Details of your coding project

Apothesis currently cannot handle surface reactions. That said, the primary target of the code project is to enable Apothesis to handle surface reactions of the form:

A -> S(solid) + By products ...

The development will be in `C++`.

## Expected impact

This package will be a useful asset for **GeomScale** since it will broader the spectrum of scientific communities that **GeomScale** targets. Moreover, there is a tight connection between kinetic Monte Carlo and Monte Carlo algorithms for sampling and integration from convex regions and this connection will be highlighted and exploited for the benefit of the community.

## Mentors

Nikolaos Cheimarios <n.cheimarios at gmail.com> is an expert computational chemistry, in particular software development, numerical solution of partial differential equations, transport phenomena, non-linear phenomena, stochastic processes, molecular simulations and high performance computing (HPC) in CPU and GPU .

Vissarion Fisikopoulos <vissarion.fisikopoulos at gmail.com> is an expert in mathematical software, computational geometry and optimization, and has previous GSOC mentoring experience with Boost C++ libraries (2016-2019) and the R-project (2018-2019).

Students, please contact both mentors below after completing at least one of the tests below.

## Tests

Students, please do one or more of the following tests before contacting the mentors above.

MENTORS: write several tests that potential students can do to demonstrate their capabilities for this particular project.

*e.g.*
- Easy: something simple, e.g. download, compile and run a simple example with a library.
- Medium: something a bit more complicated. Solve a simple issue in a library, write a script or small part of code for some simple functionality.
- Hard: implement some core functionality.

## Solutions of tests

Students, please post a link to your test results here.
- EXAMPLE STUDENT 1 NAME, LINK TO GITHUB PROFILE, LINK TO TEST RESULTS.
