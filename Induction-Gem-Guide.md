Authors: Samuel Cupp, Leo Werneck, and Zach Etienne

### Required and recommended citations:
* **(Required)** GRHayL (TBD)
* **(Required)** Etienne, Z. B., Paschalidis, V., Haas R., Mösta P., and Shapiro, S. L. IllinoisGRMHD: an open-source, user-friendly GRMHD code for dynamical spacetimes. Class. Quantum Grav. 32 (2015) 175009. ([arxiv:1501.07276](http://arxiv.org/abs/1501.07276)).
* **(Recommended)** Del Zanna, L., Bucciantini N., Londrillo, P. An efficient shock-capturing central-type scheme for multidimensional relativistic flows - II. Magnetohydrodynamics. A&A 400 (2) 397-413 (2003). DOI: 10.1051/0004-6361:20021641 ([astro-ph/0210618](https://arxiv.org/abs/astro-ph/0210618)).

# Introduction

The `Induction` gem provides several functions assist with computing the right-hand sides (RHS) for the induction equation. These functions are split between those which are naturally computed in a single direction (flux contributions to $A_i^\mathrm{RHS}$) and those which are direction-independent ($\tilde{\Phi}^\mathrm{RHS}$ and gauge contributions to $A_i^\mathrm{RHS}$).

# General Design

To compute the RHS, several considerations have to be made. First, we need to decide if we have staggered variables. Currently, all `GRHayL` functions assume that the vector potential $A_i$ is staggered in the perpendicular directions (i.e. $A_x$ is staggered in the y,z directions and $A_y$ is staggered in the x,z directions). Due to the implementation of the HLL flux, `GRHayL`'s notation also assumes the presence of a $B^i$ staggered in one direction (i.e. $B^x$ is staggered in the x direction and $B^y$ is staggered in the y direction). However, note that since all `GRHayL` functions only take stencils of variables, whether there is actually a grid variable $B_\mathrm{stagger}$ is entirely unknown to `GRHayL`, so long as it is able to be passed the expected variables. The scalar potential $\tilde{Phi}$ is fully staggered to (i+1/2,j+1/2,k+1/2).

## Flux Terms

`GRHayL` currently only implements the Harten, Lax, and van Leer (HLL) flux method (see e.g. [Del Zanna, Bucciantini & Londrillo](https://arxiv.org/abs/astro-ph/0210618)). This is provided with the `ghl_HLL_2D_flux` functions:

```
double ghl_HLL_2D_flux_with_B(const double psi6, const HLL_2D_vars *restrict vars);
double ghl_HLL_2D_flux_with_Btilde(const HLL_2D_vars *restrict vars);
```
which directly return the RHS contribution. The flux computation is completely independent of direction, as all the data simply needs to be properly packed into the `HLL_2D_vars` struct. The difference between the two functions is based on whether the staggered $B^i$ is densitized or not. The flux calculation is more naturally computed from the densitized $\tilde{B}$ field, so the function which takes undensitized $B$ needs $\psi^6$ to densitize $B$ internally.

The `ghl_HLL_2D_vars` struct is more complicated than most GRHayL structs due to the cross-product terms that require different coordinates depending on the component of the RHS being computed. As such, it is highly recommended that users read the function documentation before using. These functions requires multiple reconstructions of the velocities to get to the staggered gridpoint of $A_i$, and improperly packing the struct will cause unexpected behavior.

## Gauge Terms

`GRHayL` implements the RHS of $\tilde{\Phi}^\mathrm{RHS}$ and the gauge terms of $A_i^\mathrm{RHS}$ in the same function. However, these calculations require stencils of quantities that have to be computed. To make the gem infrastructure-agnostic (and to help with OMP parallelism), we split this into two separate stages. First, we provide a variety of interpolators which take spacetime quantities and $A_i$ and compute interpolated quantities. Second, we provide a function to compute $\tilde{\Phi}^\mathrm{RHS}$ using these quantities. The contribution to $A_i^\mathrm{RHS}$ is directly computed from the interpolated quantities, so we do not provide a function for this.

We provide a set of 'interpolate_with_*' functions which fill an `induction_interp_vars` struct. The returned values are $\alpha \Phi \beta^j A_j$ (a.k.a $A_i^\mathrm{RHS}$ on the fully staggered grid and $\sqrt{-g}\A^i$ on the same staggered grid as $A_i$. The different flavors of these functions depend on the metric quantities available. Depending on the spacetime code, these quantities could be cell-centered or vertex-centered. Additionally, we provide a cell-centered BSSN variant which mimics the behavior of the original IllinoisGRMHD code.

# Usage Example \[Back to [top](#top)\]

This example is taken from the `GRHayL_IGM` implementation in [evaluate_MHD_rhs.c](https://github.com/SamuelCupp/GRHayL_beta/blob/main/implementations/GRHayL_IGM/src/evaluate_MHD_rhs.c). While this function computes all the RHS variables, only the outline of steps for the induction equation will be included here. Reconstructed variables will be denoted with an $R$ followed by the coordinates they've been reconstructed in.

## Steps

1. Reconstruct $\rho_b$, pressure, $v^i$, $^x$, $B^z$ $\underline{B}_y$ in the $x$ direction using `simple_ppm`
2. Compute the characteristic speeds in the $x$ direction using `calculate_characteristic_speed_dirn0`
2. 
