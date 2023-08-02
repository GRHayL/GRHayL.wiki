# ghl_enforce_primitive_limits_and_compute_u0

```c
void ghl_enforce_primitive_limits_and_compute_u0(
    const ghl_parameters *restrict params,
    const ghl_eos_parameters *restrict eos,
    const ghl_metric_quantities *restrict ADM_metric,
    ghl_primitive_quantities *restrict prims,
    int *restrict speed_limited)
```

## Input Arguments:
- params
  - Type: ghl_parameters*
  - Description: pointer to a [ghl_parameters](https://github.com/GRHayL/GRHayL/wiki/ghl_parameters) struct
- eos
  - Type: ghl_eos_parameters*
  - Description: pointer to a [ghl_eos_parameters](https://github.com/GRHayL/GRHayL/wiki/ghl_eos_parameters) struct
- ADM_metric
  - Type: `ghl_metric_quantities`*
  - Description: A pointer to a [ghl_metric_quantities](https://github.com/GRHayL/GRHayL/wiki/ghl_metric_quantities) struct containing the ADM metric
- prims
  - Type: `ghl_primitive_quantities`*
  - Description: A pointer to a [ghl_primitive_quantities](https://github.com/GRHayL/GRHayL/wiki/ghl_primitive_quantities) struct

## Output Arguments:
- prims
  - Type: `ghl_primitive_quantities`*
  - Description: A pointer to a [ghl_primitive_quantities](https://github.com/GRHayL/GRHayL/wiki/ghl_primitive_quantities) struct


## Returns `void`

# Function Description

The `ghl_enforce_primitive_limits_and_compute_u0` function uses the EOS information in `eos` to apply simulation limits to the primitives in `prims`.

TODO
