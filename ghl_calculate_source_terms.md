# ghl_calculate_source_terms

```c
void ghl_calculate_source_terms(
      const ghl_eos_parameters *restrict eos,
      ghl_primitive_quantities *restrict prims,
      const ghl_metric_quantities *restrict metric,
      const ghl_metric_quantities *restrict metric_derivs_x,
      const ghl_metric_quantities *restrict metric_derivs_y,
      const ghl_metric_quantities *restrict metric_derivs_z,
      const ghl_extrinsic_curvature *restrict curv,
      ghl_conservative_quantities *restrict cons)
```

## Input Arguments:
- eos
  - Type: ghl_eos_parameters*
  - Description: pointer to a [[ghl_eos_parameters]] struct
- prims
  - Type: ghl_primitive_quantities*
  - Description: pointer to a [[ghl_primitive_quantities]] struct
- metric_derivs_x
  - Type: `ghl_metric_quantities`*
  - Description: A pointer to a [[ghl_metric_quantities]] struct containing the derivatives of the ADM metric in the `x` direction
- metric_derivs_y
  - Type: `ghl_metric_quantities`*
  - Description: A pointer to a [[ghl_metric_quantities]] struct containing the derivatives of the ADM metric in the `y` direction
- metric_derivs_z
  - Type: `ghl_metric_quantities`*
  - Description: A pointer to a [[ghl_metric_quantities]] struct containing the derivatives of the ADM metric in the `z` direction
- curv
  - Type: `ghl_extrinsic_curvature`*
  - Description: A pointer to a [[ghl_extrinsic_curvature]] struct

## Output Arguments:
- cons
  - Type: `ghl_conservative_quantities`*
  - Description: A pointer to a [[ghl_conservative_quantities]] struct containing the source contributions to the RHS for each conservative variable

## Returns `void`

# Function Description

The `ghl_calculate_source_terms` function computes the source terms in the RHSs of the hydrodynamic conservative variables. The only source terms in the standard ideal GRMHD formulation (without radiation contributions) are for $\tau$ and $\tilde{S}_i$. These take the form of

$$
\tau^\mathrm{source\ RHS} = \alpha \sqrt{\gamma} \left[\Theta^{ij} K_{ij} - \left(T^{00}\beta^i + T^{0i} \right) \partial_i\alpha \right]
$$

$$
\tilde{S}\_i^\mathrm{source\ RHS} = \frac{\alpha\sqrt{\gamma}}{2} T^{\mu\nu} g\_{\mu\nu,i}
$$

where $\Theta^{ij} \equiv T^{00}\beta^i\beta^j + 2 T^{0i}\beta^j + T^{ij}$. All other elements of `cons` are unset and should not be used.