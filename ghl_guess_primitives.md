# ghl_guess_primitives

```c
void ghl_guess_primitives(
      const ghl_eos_parameters *restrict eos,
      const ghl_metric_quantities *restrict ADM_metric,
      const ghl_conservative_quantities *restrict cons_undens,
      ghl_primitive_quantities *restrict prims)
```

## Input Arguments:
- eos
  - Type: ghl_eos_parameters*
  - Description: pointer to a [[ghl_eos_parameters]] struct
- ADM_metric
  - Type: `ghl_metric_quantities`*
  - Description: A pointer to a [[ghl_metric_quantities]] struct containing the ADM metric
- cons_undens
  - Type: `ghl_conservative_quantities`*
  - Description: A pointer to a [[ghl_conservative_quantities]] struct containing undensitized conservatives
- prims
  - Type: `ghl_primitive_quantities`*
  - Description: A pointer to a [[ghl_primitive_quantities]] struct containing an initial guess

## Output Arguments:
- prims
  - Type: `ghl_primitive_quantities`*
  - Description: A pointer to a [[ghl_primitive_quantities]] struct containing the initial guess for Con2Prim

## Returns `void`

# Function Description

This routine computes an initial guess for the primitive variables. All the Con2Prim solvers use iterative methods and require an initial guess. This can be provided by the user (for example, by using the previous timestep's values), but this function can also be used to compute a guess if that data is not available. The original IllinoisGRMHD code used this method instead of using data from the previous timestep.