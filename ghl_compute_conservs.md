# ghl_compute_conservs

```c
void ghl_compute_conservs(
      const ghl_metric_quantities *restrict ADM_metric,
      const ghl_ADM_aux_quantities *restrict metric_aux,
      const ghl_primitive_quantities *restrict prims,
      ghl_conservative_quantities *restrict cons)
```

## Input Arguments:
- ADM_metric
  - Type: `ghl_metric_quantities`*
  - Description: A pointer to a [[ghl_metric_quantities]] struct containing the ADM metric
- metric_aux
  - Type: `ghl_ADM_aux_quantities`*
  - Description: pointer to a [[ghl_ADM_aux_quantities]] struct
- prims
  - Type: `ghl_primitive_quantities`*
  - Description: A pointer to a [[ghl_primitive_quantities]] struct. Note that both `prims->eps` and `prims->u0` **must** be valid for this function.

## Output Arguments:
- cons
  - Type: `ghl_conservative_quantities`*
  - Description: pointer to [[ghl_conservative_quantities]] struct

## Returns `void`

# Function Description

The `ghl_compute_conservs` function computes the conservative variables from the primitive variables. Since this function is identical to `ghl_compute_conservs_and_Tmunu` except for the calculation of $T_{\mu\nu}$, we refer users to that function's [documentation](https://github.com/GRHayL/GRHayL/wiki/ghl_compute_conservs_and_Tmunu) for further details.