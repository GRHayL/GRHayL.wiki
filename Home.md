# Welcome to the GRHayL wiki!

The General Relativistic Hydrodynamics Library (GRHayL) is an infrastructure-agnostic magnetohydrodynamics code library designed for modular development of GRMHD code. The library is divided into independent modules, or "gems", which provide various features needed for GRMHD simulations. The core GRHayL "chalice" provides core connective tissue in the form of C structs and very simple functions that act only on these structs.

Adding onto [GRHayL_Core](https://github.com/GRHayL/GRHayL/wiki/GRHayL_Core-Guide) are several gems which provide specific features. These currently include [Atmosphere](Atmosphere-Gem-Guide), [Con2Prim](Con2Prim-Gem-Guide), [EOS](EOS-Gem-Guide), [Flux_Source](Flux_Source-Gem-Guide), [Induction](Induction-Gem-Guide), Neutrinos, and [Reconstruction](Reconstruction-Gem-Guide). Each gem implements infrastructure-agnostic functions for computing quantities for GRMHD simulations. Individual pages summarize the provided features of these gems.

When using GRHayL, please consult the [citation guide](https://github.com/GRHayL/GRHayL/wiki/Citation-and-License-Guide) for information on the citations for various components of the library.