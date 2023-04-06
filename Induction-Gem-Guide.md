<a id='top'></a>

Authors: Samuel Cupp, Leo Werneck, and Zach Etienne

*This module is currently under development**

### Required and recommended citations:
* **(Required)** GRHayL (TBD)
* **(Required)** Etienne, Z. B., Paschalidis, V., Haas R., Mösta P., and Shapiro, S. L. IllinoisGRMHD: an open-source, user-friendly GRMHD code for dynamical spacetimes. Class. Quantum Grav. 32 (2015) 175009. ([arxiv:1501.07276](http://arxiv.org/abs/1501.07276)).
* **(Recommended)** Del Zanna, L., Bucciantini N., Londrillo, P. An efficient shock-capturing central-type scheme for multidimensional relativistic flows - II. Magnetohydrodynamics. A&A 400 (2) 397-413 (2003). DOI: 10.1051/0004-6361:20021641 ([astro-ph/0210618](https://arxiv.org/abs/astro-ph/0210618)).

# Introduction \[Back to [top](#top)\]

The `Induction` gem provides several functions assist with computing the right-hand sides (RHS) for the induction equation. These functions are split between those which are naturally computed in a single direction (flux contributions to $A_i^{\rm RHS}$) and those which are direction-independent ($\tilde{\Phi}^{\rm RHS}$ and gauge contributions to $A_i^{\rm RHS}$).

# General Design \[Back to [top](#top)\]

To compute the RHS, several considerations have to be made. First, we need to decide if we have staggered variables. Currently, all `GRHayL` functions assume that the vector potential $A_i$ is staggered in the perpendicular directions (i.e. $A_x$ is staggered in the y,z directions and $A_y$ is staggered in the x,z directions). Due to the implementation of the HLL flux, `GRHayL`'s notation also assumes the presence of a $B^i$ staggered in one direction (i.e. $B^x$ is staggered in the x direction and $B^y$ is staggered in the y direction). However, note that since all `GRHayL` functions only take stencils of variables, whether there is actually a grid variable $B_{\stagger}$ is entirely unknown to `GRHayL`, so long as it is able to be passed the expected variables. The scalar potential $\underline{\tilde{Phi}}$ is fully staggered to (i+1/2,j+1/2,k+1/2). For clarity, we will label any staggered variables using $\underline{A}$.

TODO: give explicit definition of $B$, since we do differ from e.g. Noble2D by factor

## Flux Terms \[Back to [top](#top)\]

`GRHayL` currently only implements the Harten, Lax, and van Leer (HLL) flux method (see e.g. [Del Zanna, Bucciantini & Londrillo](https://arxiv.org/abs/astro-ph/0210618)). This is provided with the `HLL_flux` function:

```
double HLL_flux(const A_no_gauge_vars *restrict vars)
```
which directly returns the RHS contribution. The flux computation is completely independent of direction, as all the data simply needs to be properly packed into the `A_no_gauge_vars` struct. The A_no_gauge_vars struct is more complicated than most structs due to the cross-product terms that require different coordinates depending on the component of the RHS being computed. As such, it is highly recommended that users read the [HLL Flux](https://github.com/SamuelCupp/GRHayL_beta/wiki/HLL-Flux) documentation before using. This function requires multiple reconstructions of the velocities to get to the staggered gridpoint of $underline{A}_i$, and improperly packing the struct will cause unexpected behavior.

## Gauge Terms \[Back to [top](#top)\]

`GRHayL` implements the RHS of $\underline{\tilde{\Phi}}^{\rm RHS}$ and the gauge terms of $\underline{A}_i^{\rm RHS}$ in the same function. However, these calculations require stencils of quantities that have to be computed. To make the gem infrastructure-agnostic (and to help with OMP parallelism), the two functions `interpolate_for_A_gauge_rhs` and `calculate_phitilde_and_A_gauge_rhs` are provided to assist with computing these RHS values.

The first function
```
void interpolate_for_A_gauge_rhs(
      A_gauge_vars *restrict gauge_vars,
      A_gauge_rhs_vars *restrict gauge_rhs_vars)
```
takes stencils of the metric quantities and $\underline{A}_i$ and computes intermediaries for the second function. The documentation for interpolate_for_A_gauge_rhs(TODO: link) provides more details about the input and output structs and the expected stencils.

The required input variables are the inverse BSSN metric $\tilde{g}^{ij}$, the BSSN variable $\psi$, the lapse and shift, and the vector potential $\underline{A}_i$.

The output variables are the lapse, shift, and $\alpha \Phi - \beta^j A_j$ interpolated to the staggered location of $\underline{\tilde{\Phi}}$ (i+1/2,j+1/2,k+1/2), and $\alpha \sqrt{gamma} A_i$ interpolated to the location of $A_i$.


The second function
```
void calculate_phitilde_and_A_gauge_rhs(
      const double Lorenz_damping_factor,
      A_gauge_rhs_vars *restrict vars)
```
takes stencils of the intermediate quantities and returns $\underline{\tilde{\Phi}}^{\rm RHS}$ and the gauge contribution to $\underline{A}_i{\rm RHS}$. While users are free to compute these intermediate quantities in their own way, it is highly recommended to use the two functions together.



# Usage Example \[Back to [top](#top)\]

This example is taken from the `GRHayL_IGM` implementation in [evaluate_MHD_rhs.c](https://github.com/SamuelCupp/GRHayL_beta/blob/main/implementations/GRHayL_IGM/src/evaluate_MHD_rhs.c). While this function computes all the RHS variables, only the outline of steps for the induction equation will be included here. Reconstructed variables will be denoted with an $R$ followed by the coordinates they've been reconstructed in.

## Steps

1. Reconstruct $\rho_b$, pressure, $v^i$, $^x$, $B^z$ $\underline{B}_y$ in the $x$ direction using `simple_ppm`
2. Compute the characteristic speeds in the $x$ direction using `calculate_characteristic_speed_dirn0`
2. 
