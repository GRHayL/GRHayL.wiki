Authors: Samuel Cupp, Leo Werneck, Terrence Pierre Jacques, and Zach Etienne

### Required and recommended citations:
* **(Required)** GRHayL (TBD)
* **(Required)** Etienne, Z. B., Paschalidis, V., Haas R., Mösta P., and Shapiro, S. L. IllinoisGRMHD: an open-source, user-friendly GRMHD code for dynamical spacetimes. Class. Quantum Grav. 32 (2015) 175009. ([arxiv:1501.07276](http://arxiv.org/abs/1501.07276)).
* **(Recommended)** Etienne, Liu, Paschalidis, and Shapiro. General relativistic simulations of black hole-neutron star mergers: Effects of magnetic fields (2012). ([arxiv:1501.07276](https://arxiv.org/abs/1112.0568v4)).

# Introduction

The `Reconstruction` gem provides a variety of conservative-to-primitive routines.several functions assist with computing the right-hand sides (RHS) for the induction equation. These functions are split between those which are naturally computed in a single direction (flux contributions to $A_i^\mathrm{RHS}$) and those which are direction-independent ($\tilde{\Phi}^\mathrm{RHS}$ and gauge contributions to $A_i^\mathrm{RHS}$).