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
As shown in the table, we provide 4 different flavors of the Noble solvers. All the `Noble` routines use a Newton-Raphson method to find values from which we can compute the primitives. The GRHayL implementation inherits its Noble routines from IllinoisGRMHD, which itself took the core Noble solvers from the [HARM](https://arxiv.org/abs/astro-ph/0301509) code.

All the Noble routines compute the quantity

$$
Z\equiv \frac{W^2 \tilde{D} h}{\psi^6}
$$

where $W$ is the Lorentz factor, $\tilde{D} = \sqrt{\gamma} D = \sqrt{\gamma} W \rho$ is the densitized density used by `GRHayL`, and $h$ is the enthalpy. The `Noble2D` routine also computes the squared 4-velocity $u^2$. The variable $\tilde{D}$ is also sometimes referred to as $\rho_*$.

### Noble2D


## Font1D


# Tabulated EOS

## Palenzuela1D