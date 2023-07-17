# ghl_interpolate_with_cell_centered_ADM

```
void ghl_interpolate_with_cell_centered_ADM(
      const ghl_metric_quantities metric_stencil[2][2][2],
      const double Ax_stencil[3][3][3],
      const double Ay_stencil[3][3][3],
      const double Az_stencil[3][3][3],
      const double phitilde,
      induction_interp_vars *restrict interp_vars)
```

## Input Arguments:
- metric_stencil
  - Type: `metric_quantities`[2][2][2]
  - Description: A multidimensional array of [ghl_HLL_2D_vars](https://github.com/GRHayL/GRHayL/wiki/ghl_HLL_2D_vars) struct. This contains the reconstructed values for the velocities, $\tilde{B}$ field, and characteristic speeds.

## Output Arguments:
- interp_vars
  - Type *`induction_interp_vars`
  - Description: A pointer to a [] struct. This contains the interpolated quantities for use in calculating $A_i^\mathrm{RHS}$ and $\tilde{\Phi}^\mathrm{RHS}$.

# Function Description

The `ghl_interpolate_with_cell_centered_ADM` function computes the elements of `interp_vars` using a cell-centered ADM metric input. The `metric_stencil` elements requires some auxiliary quantities to be filled, so it is recommended to use the `ghl_initialize_metric` function to fill this struct.