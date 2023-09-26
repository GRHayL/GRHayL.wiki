# ghl_initialize_conservatives

```c
void ghl_initialize_conservatives(
      const double rho, const double tau,
      const double S_x, const double S_y, const double S_z,
      const double Y_e, const double entropy,
      ghl_conservative_quantities *restrict cons)
```

## Input Arguments:
- rho
  - Type: double
  - Description: density $\rho$
- tau
  - Type: double
  - Description: energy variable $\tau$
- S_x, S_y, S_z
  - Type: double
  - Description: momentum variable $S_i$
- entropy
  - Type: double
  - Description:  densitized entropy of the fluid

## Output Arguments:
- cons
  - Type: pointer to [[ghl_conservative_quantities]] struct

## Returns `void`

# Function Description

The `ghl_initialize_conservatives` function takes pointwise information about the hydrodynamic conservative variables and uses it to initialize every element of the given [[ghl_conservative_quantities]] struct. This struct is used for both densitized and undensitized conservative variables, and Con2Prim functions which expect the undensitized values explicitly state this in their documentation.
