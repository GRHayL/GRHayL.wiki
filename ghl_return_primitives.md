# ghl_return_primitives

```c
void ghl_return_primitives(
      const ghl_primitive_quantities *restrict prims,
      double *restrict rho, double *restrict press, double *restrict epsilon,
      double *restrict vx, double *restrict vy, double *restrict vz,
      double *restrict Bx, double *restrict By, double *restrict Bz,
      double *restrict entropy, double *restrict Y_e, double *restrict temperature)
```

## Input Arguments:
- prims
  - Type: ghl_primitive_quantities*
  - Description: pointer to [ghl_primitive_quantities](https://github.com/GRHayL/GRHayL/wiki/ghl_primitive_quantities) struct

## Output Arguments:
- rho
  - Type: double*
  - Description: pointer to baryonic density $\rho_b$
- pressure
  - Type: double*
  - Description: pointer to fluid pressure $P$
- epsilon
  - Type: double*
  - Description: pointer to TODO $\epsilon$
- vx, vy, vz
  - Type: double*
  - Description: pointers to x, y, and z components of the velocity, respectively.
- Bx, By, Bz
  - Type: double*
  - Description: pointers to x, y, and z components of the magnetic field, respectively.
- entropy
  - Type: double*
  - Description: pointer to entropy of the fluid
- Y_e
  - Type: double*
  - Description: pointer to electron fraction
- temperature
  - Type: double*
  - Description: pointer to temperature

## Returns `void`

# Function Description

The `ghl_return_primitives` function takes data from the `ghl_primitive_quantities` struct and unpacks (i.e. copies) the data into the memory locations passed to the function.
