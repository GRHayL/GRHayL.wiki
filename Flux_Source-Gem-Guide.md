Authors: Samuel Cupp, Leo Werneck, Terrence Pierre Jacques, and Zach Etienne

# Introduction

The `Flux_Source` gem provides the functions necessary to compute the right-hand sides (RHS) for the hydrodynamic variables. This includes computing characteristic speeds, fluxes, and RHS source terms. The currently available flux method uses HLLE flux-conservative approach, and the primitive variable inputs are expected to be at cell faces. To compute these, see the [Reconstruction gem](Reconstruction-Gem-Guide) on how to reconstruct variables using GRHayL. The source terms also require metric derivatives, and these can be computed in whatever way is most natural to the surrounding code and provided as input to those functions.

For a full list of provided functions, see the [Flux_Source Function Directory](Flux_Source-Function-Directory).