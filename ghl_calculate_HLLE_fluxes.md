# ghl_calculate_HLLE_fluxes

```c
void (*ghl_calculate_HLLE_fluxes_dirn0)(
      const ghl_primitive_quantities *restrict prims_r,
      const ghl_primitive_quantities *restrict prims_l,
      const ghl_eos_parameters *restrict eos,
      const ghl_metric_quantities *restrict ADM_metric_face,
      const double cmin,
      const double cmax,
      ghl_conservative_quantities *restrict cons_fluxes)
```

## Input Arguments:
- prims_r
  - Type: `ghl_primitive_quantities`*
  - Description: A pointer to a [[ghl_primitive_quantities]] struct with data for the right side of the cell face
- prims_l
  - Type: `ghl_primitive_quantities`*
  - Description: A pointer to a [[ghl_primitive_quantities]] struct with data for the left side of the cell face
- eos
  - Type: ghl_eos_parameters*
  - Description: pointer to a [[ghl_eos_parameters]] struct
- ADM_metric_face
  - Type: `ghl_metric_quantities`*
  - Description: A pointer to a [[ghl_metric_quantities]] struct containing the ADM metric at the cell face
- cmin
  - Type: double
  - Description: characteristic speed $c^{-}$
- cmax
  - Type: double
  - Description: characteristic speed $c^{+}$

## Output Arguments:
- cons
  - Type: `ghl_conservative_quantities`*
  - Description: A pointer to a [[ghl_conservative_quantities]] struct containing the fluxes for each conservative variable

## Returns `void`

# Function Description

The `ghl_calculate_HLLE_fluxes` functions compute the numerical fluxes for the RHSs of the hydrodynamic conservative variables. This comes in many different flavors. The prototype shown above is for the x direction (`dirn0`), and the other two directions simply change to `dirn1` or `dirn2` for y and z, respectively. Additionally, entropy evolution requires the computation of fluxes for the entropy, and tabulated EOS requires the computation of fluxes for the electron fraction. The EOS initialization functions automatically swap out the specific EOS+entropy variant depending on input parameters, so using the general function is recommended. All the variants are listed in the [Flux_Source Function Directory](Flux_Source-Function-Directory).

Each variable uses the HLL approximate Riemann solver, for which the fluxes take the form

$$
F^\mathrm{HLL} = \frac{ c^{-} F_r + c^{+} F_\ell - c^{+} c^{+}( U_r - U_\ell )}{c^{+} + c^{-}}
$$

All these fluxes are stored in the corresponding conservative variable element of `cons`.