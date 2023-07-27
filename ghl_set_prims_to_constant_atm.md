# ghl_set_prims_to_constant_atm

```c
void ghl_set_prims_to_constant_atm(
      const ghl_eos_parameters *restrict eos,
      ghl_primitive_quantities *restrict prims)
```

## Input Arguments:
- eos
  - Type: ghl_eos_parameters*
  - Description: pointer to [ghl_eos_parameters](TODO) struct

## Output Arguments:
- prims
  - Type: ghl_primitive_quantities*
  - Description: pointer to [ghl_primitive_quantities](https://github.com/GRHayL/GRHayL/wiki/ghl_primitive_quantities) struct

## Returns `void`
- $A_i$ RHS from fluxes

# Function Description

The `ghl_set_prims_to_constant_atm` function sets the given primitive struct to a constant atmosphere using the provided EOS information.
