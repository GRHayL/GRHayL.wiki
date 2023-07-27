# ghl_initialize_extrinsic_curvature

```c
void ghl_initialize_extrinsic_curvature(
      const double Kxx, const double Kxy, const double Kxz,
      const double Kyy, const double Kyz, const double Kzz,
      ghl_extrinsic_curvature *restrict curv)
```

## Input Arguments:
- Kxx, Kxy, Kxz, Kyy, Kyz, Kzz
  - Type: double
  - Description:  individual component values of the extrinsic curvature $K_{i j}$ 

## Output Arguments:
- cons
  - Type: pointer to [ghl_extrinsic_curvature](https://github.com/GRHayL/GRHayL/wiki/ghl_extrinsic_curvature) struct

## Returns `void`

# Function Description

The `ghl_initialize_extrinsic_curvature` function takes pointwise information about the extrinsic curvature and uses it to initialize every element of the given `ghl_extrinsic_curvature` struct.
