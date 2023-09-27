Authors: Samuel Cupp, Leo Werneck, Terrence Pierre Jacques, and Zach Etienne

### Required and recommended citations:
* **(Required)** GRHayL (TBD)
* **(Recommended)** Etienne, Z. B., Paschalidis, V., Haas R., Mösta P., and Shapiro, S. L. IllinoisGRMHD: an open-source, user-friendly GRMHD code for dynamical spacetimes. Class. Quantum Grav. 32 (2015) 175009. ([arxiv:1501.07276](http://arxiv.org/abs/1501.07276)).

# Introduction

The `Reconstruction` gem provides several methods for computing the face values of the hydrodynamic quantities. These are needed for computing numerical fluxes in the `Flux_Source` gem. Naively interpolating hydrodynamic quantities leads to smoothing out of the variables. Since shocks are a common feature of many hydrodynamic systems, interpolations are insufficient to properly capture the physics. Reconstruction instead computes a right and left value for the face and uses those to compute the fluxes. These reconstructions can be handled far more carefully in the presence of shocks than interpolations, allowing for more accurate numerics. We currently provide several total variation diminishing (TVD) methods, with others (such as WENO) planned for future inclusion.

# Methods

All the methods return the left and right face for a single face instead of returning the face values for a cell. This allows for easier pointwise operations and computation of fluxes. However, if one wants to compute the individual faces and store them (saves some computation at significant memory expense), it is possible to do this as well using the lower-level functions in GRHayL.

## PLM

We currently have methods we collectively refer as piecewise linear methods (PLM). These are all built on top of the simple [[ghl_minmod]] and [[ghl_maxmod]] routines. They are the minmod ([[ghl_minmod_reconstruction]]), monotonized-central method ([[ghl_mc_reconstruction]]) and superbee ([[ghl_superbee_reconstruction]]) methods.

## PPM

The highest order method currently in GRHayL is the piecewise parabolic method (PPM). This method uses information about the pressure to determine if there is a shock and uses additional flattening, monotonizing, and other algorithms to compute the face values. The most generally useful functions are [[ghl_ppm]] and [[ghl_ppm_no_rho_P]], which both compute the face values for a set of variables. Because the method treats the density differently, it needs to know which variable is the density. Pressure values always have to be passed in even if pressure isn't being reconstructed, but generally pressure is only reconstructed at the same time as density. Hence, the two functions provide the most common use cases for PPM.

To get the faces for a cell or reconstruct a single variable, the [[ghl_ppm_Ur_Ul]] and [[ghl_ppm_Ur_Ul_no_rho_P]] functions provide this functionality. Note that this will require properly pairing up the face values with the correct faces later (the details depending on the core infrastructure and implementation). An example of this is in the PPM functions.