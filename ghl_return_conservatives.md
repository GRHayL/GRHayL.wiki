# ghl_return_conservatives

```c
void ghl_return_conservatives(
      const ghl_conservative_quantities *restrict cons,
      double *restrict rho, double *restrict tau,
      double *restrict S_x, double *restrict S_y, double *restrict S_z,
      double *restrict Y_e, double *restrict entropy)
```

## Input Arguments:
- cons
  - Type: ghl_conservative_quantities*
  - Description: pointer to [ghl_conservative_quantities](https://github.com/GRHayL/GRHayL/wiki/ghl_conservative_quantities) struct

## Output Arguments:
- rho
  - Type: double*
  - Description: pointer to density $\rho$
- tau
  - Type: double*
  - Description: pointer to energy variable $\tau$
- S_x, S_y, S_z
  - Type: double*
  - Description: pointer to momentum variable $S_i$
- entropy
  - Type: double*
  - Description: pointer to densitized entropy of the fluid

## Returns `void`

# Function Description

The `ghl_return_conservatives` function takes data from the `ghl_conservative_quantities` struct and unpacks (i.e. copies) the data into the memory locations passed to the function.
