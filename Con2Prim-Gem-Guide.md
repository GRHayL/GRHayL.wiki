Authors: Samuel Cupp, Leo Werneck, and Zach Etienne

### Required and recommended citations:
* **(Required)** GRHayL (TBD)
* **(Recommended)** Etienne, Z. B., Paschalidis, V., Haas R., Mösta P., and Shapiro, S. L. IllinoisGRMHD: an open-source, user-friendly GRMHD code for dynamical spacetimes. Class. Quantum Grav. 32 (2015) 175009. ([arxiv:1501.07276](http://arxiv.org/abs/1501.07276)).
* **(Recommended)** Etienne, Liu, Paschalidis, and Shapiro. General relativistic simulations of black hole-neutron star mergers: Effects of magnetic fields (2012). ([arxiv:1112.0568](https://arxiv.org/abs/1112.0568v4)).

# Introduction

The `Con2Prim` gem provides a variety of conservative-to-primitive routines for both hybrid and tabulated equation of state. There is no (known) closed-form solution that allows for directly computing the primitive variables from the conservative variables, so this inversion must be done numerically using an iterative solver. Here we briefly describe the provided Con2Prim methods and link to the function documentation pages.

# Hybrid EOS

The routines provided for the hybrid (a.k.a. piecewise polytrope) equation of state are given in the table below.

| Method         | Function Name            | Method Paper |
|:--------------:|:------------------------:|:------------:|
| Noble2D        | ghl_Noble2D              | [Noble _et al._ (2006)](https://arxiv.org/abs/astro-ph/0512420) |
| Noble1D        | ghl_Noble1D              | [Noble _et al._ (2006)](https://arxiv.org/abs/astro-ph/0512420) |
| Noble1D with entropy| ghl_Noble1D_entropy | ? |
| Font1D| ghl_Font1D | ? |

## Noble routines

### Noble2D


## Font1D


# Tabulated EOS

## Palenzuela1D