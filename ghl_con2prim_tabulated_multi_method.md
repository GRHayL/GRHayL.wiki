# ghl_con2prim_tabulated_multi_method

```c
int ghl_con2prim_tabulated_multi_method(
      const ghl_parameters *restrict params,
      const ghl_eos_parameters *restrict eos,
      const ghl_metric_quantities *restrict ADM_metric,
      const ghl_ADM_aux_quantities *restrict metric_aux,
      const ghl_conservative_quantities *restrict cons_undens,
      ghl_primitive_quantities *restrict prims,
      ghl_con2prim_diagnostics *restrict diagnostics)
```

## Input Arguments:
- params
  - Type: `ghl_parameters`*
  - Description: A pointer to a [[ghl_parameters]] struct
- eos
  - Type: ghl_eos_parameters*
  - Description: pointer to a [[ghl_eos_parameters]] struct
- ADM_metric
  - Type: `ghl_metric_quantities`*
  - Description: A pointer to a [[ghl_metric_quantities]] struct containing the ADM metric
- metric_aux
  - Type: `ghl_ADM_aux_quantities`*
  - Description: A pointer to a [[ghl_ADM_aux_quantities]] struct
- cons_undens
  - Type: `ghl_conservative_quantities`*
  - Description: A pointer to a [[ghl_conservative_quantities]] struct containing undensitized conservatives
- prims
  - Type: `ghl_primitive_quantities`*
  - Description: A pointer to a [[ghl_primitive_quantities]] struct containing an initial guess

## Output Arguments:
- prims
  - Type: `ghl_primitive_quantities`*
  - Description: A pointer to a [[ghl_primitive_quantities]] struct containing the recovered primitives
- diagnostics
  - Type: `ghl_con2prim_diagnostics`*
  - Description: pointer to [[ghl_con2prim_diagnostics]] struct

## Returns `int`

Returns success/failure mode of the final Con2Prim routine:

- `retval = 0` &rarr; success

- `retval > 0` &rarr; Con2Prim routine(s) failed

- `retval = -1` &rarr; invalid `c2p_key` value

# Function Description

This routine calls multiple Con2Prim routines that are compatible with the tabulated EOS. These routines are called successively in the order determined by the `params` elements `main_routine` and `backup_routine`. These elements contain the [[ghl_con2prim_method_t]] values for the chosen Con2Prim routines, with the `main_routine` being called first. If this routine fails, then the `backup_routine` functions are called until one succeeds or all chosen backups are exhausted. The `None` value can be used if less than three backups are desired.

This routine also automatically sets an initial guess for the primitives using [[ghl_guess_primitives]] if the parameter `calc_prim_guess` is true. Otherwise, it assumes that the incoming `prims` struct contains an initial guess.