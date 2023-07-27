# ghl_compute_conservs_and_Tmunu

```c
void ghl_compute_conservs_and_Tmunu(
      const ghl_metric_quantities *restrict ADM_metric,
      const ghl_ADM_aux_quantities *restrict metric_aux,
      const ghl_primitive_quantities *restrict prims,
      ghl_conservative_quantities *restrict cons,
      ghl_stress_energy *restrict Tmunu)
```

## Input Arguments:
- ADM_metric
  - Type: `ghl_metric_quantities`*
  - Description: A pointer to a [ghl_metric_quantities](https://github.com/GRHayL/GRHayL/wiki/ghl_metric_quantities) struct containing the ADM metric
- metric_aux
  - Type: `ghl_ADM_aux_quantities`*
  - Description: pointer to a [ghl_ADM_aux_quantities](https://github.com/GRHayL/GRHayL/wiki/ghl_ADM_aux_quantities) struct
- prims
  - Type: `ghl_primitive_quantities`*
  - Description: A pointer to a [ghl_primitive_quantities](https://github.com/GRHayL/GRHayL/wiki/ghl_primitive_quantities) struct

## Output Arguments:
- cons
  - Type: `ghl_conservative_quantities`*
  - Description: pointer to [ghl_conservative_quantities](https://github.com/GRHayL/GRHayL/wiki/ghl_conservative_quantities) struct
- Tmunu
  - Type: `ghl_stress_energy`*
  - Description: pointer to [ghl_stress_energy](https://github.com/GRHayL/GRHayL/wiki/ghl_stress_energy) struct
## Returns `void`

# Function Description

The `ghl_compute_conservs_and_Tmunu` function computes the conservative variables and stress-energy tensor from the primitive variables.

TODO
