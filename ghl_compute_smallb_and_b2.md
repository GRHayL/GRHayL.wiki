# ghl_compute_smallb_and_b2

```
void ghl_compute_smallb_and_b2(
      const ghl_metric_quantities *restrict ADM_metric,
      const ghl_primitive_quantities *restrict prims,
      const double uDN[4],
      double smallb[4],
      double *restrict smallb2)
```

## Input Arguments:
- ADM_metric
  - Type: `ghl_metric_quantities`*
  - Description: A pointer to a [ghl_metric_quantities](https://github.com/GRHayL/GRHayL/wiki/ghl_metric_quantities) struct containing the ADM metric
- HLL_input_vars
  - Type: `ghl_primitive_quantities`*
  - Description: A pointer to a [ghl_primitive_quantities](https://github.com/GRHayL/GRHayL/wiki/ghl_primitive_quantities) struct

## Returns `void`

# Function Description

The `ghl_HLL_2D_flux_with_B` function computes the right-hand side for a single direction of $A_i$ using the undensitized magnetic field $B$. The specific direction $i$ is based on the data in `ghl_HLL_2D_vars`. 

Since filling this struct is less trivial than for most functions, we give a specific example assuming that we are calculating the $A_z$ term. In this case,

$$
v1 = v_x
$$

$$
v2 = v_y
$$

$$
B1 = B_\mathrm{stagger}^x
$$

$$
B2 = B_\mathrm{stagger}^y
$$

That is to say, all the "1" variables are the $x$ components, and the "2" variables are the $y$ components. Since the velocities are cell-centered---which we can refer to as having index $(i, j, k)$---they need to be computed at the correct index for $A_i$ (staggered in perpendicular directions). Generally, the hydrodynamic variables cannot simply be interpolated to due the possible presence of shocks. As such, these quantities are reconstructed to faces. Thus, we have a left and right value for a given point. The velocities have to be reconstructed twice, leading to four values.

|  $A_i^\mathrm{RHS}$ Direction  |  $v$ Reconstructed in  | $B1$ reconstructed in  | $B_2$ reconstructed in  |
|:-----------------:|:-------------:|:-----------:|:-----------:|
|         x         | y, z | z | y |
|         y         | z, x | x | z |
|         z         | x, y | y | x |