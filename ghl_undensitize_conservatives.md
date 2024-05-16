# ghl_undensitize_conservatives

```c
void ghl_undensitize_conservatives(
      const double psi6,
      const ghl_conservative_quantities *restrict cons,
      ghl_conservative_quantities *restrict cons_undens) 
```

## Input Arguments:
- psi6
  - Type: double
  - Description: the square root of the 3-metric determinant $\sqrt{\gamma}$
- cons
  - Type: `ghl_conservative_quantities`*
  - Description: pointer to [[ghl_conservative_quantities]] struct

## Output Arguments:
- cons_undens
  - Type: `ghl_conservative_quantities`*
  - Description: pointer to [[ghl_conservative_quantities]] struct containing the undensitized conservatives

## Returns `void`

# Function Description

This function takes the given value for $\psi^6 = \sqrt{\gamma}$ and uses it to undensitize the input conservatives. This is needed for Con2Prim since these routines expect the undensitized variables while most codes evolve the densitized variables.