# ghl_limit_v_and_compute_u0

```
void ghl_limit_v_and_compute_u0(
      const ghl_eos_parameters *restrict eos,
      const ghl_metric_quantities *restrict ADM_metric,
      ghl_primitive_quantities *restrict prims,
      int *restrict speed_limit)
```

## Input Arguments:
- eos
  - Type: ghl_eos_parameters*
  - Description: pointer to a [ghl_eos_parameters]() struct
- ADM_metric
  - Type: ghl_metric_quantities*
  - Description: pointer to a [ghl_metric_quantities](https://github.com/GRHayL/GRHayL/wiki/ghl_metric_quantities) struct
- prims
  - Type: ghl_primitive_quantities*
  - Description: pointer to a [ghl_primitive_quantities](https://github.com/GRHayL/GRHayL/wiki/ghl_primitive_quantities) struct

## Output Arguments:

- prims
  - Type: ghl_primitive_quantities*
  - Description: pointer to a [ghl_primitive_quantities](https://github.com/GRHayL/GRHayL/wiki/ghl_primitive_quantities) struct 
- speed_limit
  - Type: int*
  - Description: pointer to integer; set to `1` if the speed limiter is triggered

## Returns `void`

# Function Description:
The `ghl_limit_v_and_compute_u0` function applies a speed limit to $v^i$ based on `params->W_max` and computes `prims->u0`.

Let the maximum Lorenz factor be $W_\mathrm{max} \equiv 1 - \left( 1 - u^i u_i \right)^{-1\2}$