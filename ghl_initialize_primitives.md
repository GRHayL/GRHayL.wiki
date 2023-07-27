# ghl_initialize_primitives

```c
void ghl_initialize_primitives(
      const double rho, const double press, const double epsilon,
      const double vx, const double vy, const double vz,
      const double Bx, const double By, const double Bz,
      const double entropy, const double Y_e, const double temperature,
      ghl_primitive_quantities *restrict prims)
```

## Input Arguments:
- rho
  - Type: double
  - Description: baryonic density $\rho_b$
- pressure
  - Type: double
  - Description: fluid pressure $P$
- epsilon
  - Type: double
  - Description: TODO $\epsilon$
- vx, vy, vz
  - Type: double
  - Description: x, y, and z components of the velocity, respectively.
- Bx, By, Bz
  - Type: double
  - Description: x, y, and z components of the magnetic field, respectively.
- entropy
  - Type: double
  - Description:  entropy of the fluid
- Y_e
  - Type: double
  - Description: electron fraction
- temperature
  - Type: double
  - Description: temperature

## Output Arguments:
- prims
  - Type: pointer to [ghl_primitive_quantities](https://github.com/GRHayL/GRHayL/wiki/ghl_primitive_quantities) struct

## Returns `void`

# Function Description

The `ghl_initialize_primitives` function takes pointwise information about the hydrodynamic primitive variables and uses it to initialize every element of the given `ghl_primitive_quantities` struct.
