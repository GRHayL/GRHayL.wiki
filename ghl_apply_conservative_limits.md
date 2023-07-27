# ghl_apply_conservative_limits

```c
void ghl_apply_conservative_limits(
      const ghl_parameters *restrict params,
      const ghl_eos_parameters *restrict eos,
      const ghl_metric_quantities *restrict ADM_metric,
      const ghl_primitive_quantities *restrict prims,
      ghl_conservative_quantities *restrict cons,
      ghl_con2prim_diagnostics *restrict diagnostics)
```

## Input Arguments:
- params
  - Type: `ghl_parameters`*
  - Description: A pointer to a [ghl_parameters](https://github.com/GRHayL/GRHayL/wiki/ghl_parameters) struct
- eos
  - Type: ghl_eos_parameters*
  - Description: pointer to a [ghl_eos_parameters](TODO) struct
- ADM_metric
  - Type: `ghl_metric_quantities`*
  - Description: A pointer to a [ghl_metric_quantities](https://github.com/GRHayL/GRHayL/wiki/ghl_metric_quantities) struct containing the ADM 
- prims
  - Type: `ghl_primitive_quantities`*
  - Description: A pointer to a [ghl_primitive_quantities](https://github.com/GRHayL/GRHayL/wiki/ghl_primitive_quantities) struct

## Output Arguments:
- cons
  - Type: `ghl_conservative_quantities`*
  - Description: pointer to [ghl_stress_energy](https://github.com/GRHayL/GRHayL/wiki/ghl_stress_energy) struct
- diagnostics
  - Type: `ghl_con2prim_diagnostics`*
  - Description: pointer to [ghl_con2prim_diagnostics](https://github.com/GRHayL/GRHayL/wiki/ghl_con2prim_diagnostics) struct

## Returns `void`

# Function Description

The `ghl_apply_conservative_limits` function applies limits to the conservatives based on the inequalitites...TODO
