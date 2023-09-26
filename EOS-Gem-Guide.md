Authors: Samuel Cupp, Leo Werneck, and Zach Etienne

### Required and recommended citations:
* **(Required)** GRHayL (TBD)
* **(Recommended)** Etienne, Z. B., Paschalidis, V., Haas R., Mösta P., and Shapiro, S. L. IllinoisGRMHD: an open-source, user-friendly GRMHD code for dynamical spacetimes. Class. Quantum Grav. 32 (2015) 175009. ([arxiv:1501.07276](http://arxiv.org/abs/1501.07276)).

## Introduction

The `EOS` gem provides provides all the core routines to implement GRMHD code for both hybrid and tabulated equations of state. Additionally, we provide a simplified hybrid EOS. This is often referred to as the 'ideal fluid' or 'ideal gas' EOS despite the fact that all of these are ideal fluid EOS. This EOS is primarily only of interest for comparing against known results such as the Balsara tests.

## Hybrid EOS

The hybrid EOS splits the pressure into cold and thermal components, and the behavior of the thermal part is controlled with $\Gamma\_\mathrm{th}$ (see [[ghl_eos_parameters]] and [[ghl_initialize_hybrid_eos]] for implementation specifics). The EOS also contains the needed infrastructure for using piecewise polytropes, which allows the hybrid EOS to better approximate tabulated EOS without the computational expense of the full tabulated approach.


# Tabulated EOS

The tabulated EOS uses a table of computed values for many quantities to define the EOS. This EOS requires many interpolations between table  entries, as well as the ability to solve for one table variable when given other elements of the table. GRHayL provides all the code required to both read, interpolate, and compute variables in the table.