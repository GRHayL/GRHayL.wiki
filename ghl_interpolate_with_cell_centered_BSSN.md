# ghl_interpolate_with_cell_centered_BSSN

```c
void ghl_interpolate_with_cell_centered_BSSN(
      const ghl_metric_quantities metric_stencil[2][2][2],
      const double psi_stencil[2][2][2],
      const double Ax_stencil[3][3][3],
      const double Ay_stencil[3][3][3],
      const double Az_stencil[3][3][3],
      const double phitilde,
      induction_interp_vars *restrict interp_vars)
```

## Input Arguments:
- metric_stencil
  - Type: 3D array of `metric_quantities`
  - Description: A multidimensional array of [ghl_metric_quantities](https://github.com/GRHayL/GRHayL/wiki/ghl_metric_quantities) struct. This contains a stencil of the BSSN metric quantities from $(i, j, k)$ to $(i+1, j+1, k+1)$.
- psi_stencil
  - Type: 3D double array
  - Description: A multidimensional array of doubles. This contains a stencil of $\psi^6$. The stencil is from $(i, j, k)$ to $(i+1, j+1, k+1)$.
- Ax_stencil
  - Type: 3D double array
  - Description: A multidimensional array of doubles. This contains a stencil of $A_x$. The stencil is from $(i-1, j-1, k-1)$ to $(i+1, j+1, k+1)$.
- Ay_stencil
  - Type: 3D double array
  - Description: A multidimensional array of doubles. This contains a stencil of $A_y$. The stencil is from $(i-1, j-1, k-1)$ to $(i+1, j+1, k+1)$.
- Az_stencil
  - Type: 3D double array
  - Description: A multidimensional array of doubles. This contains a stencil of $A_z$. The stencil is from $(i-1, j-1, k-1)$ to $(i+1, j+1, k+1)$.

## Output Arguments:
- interp_vars
  - Type `induction_interp_vars`*
  - Description: A pointer to an [ghl_induction_interp_vars](https://github.com/GRHayL/GRHayL/wiki/ghl_induction_interp_vars) struct. This contains the interpolated quantities for use in calculating $A_i^\mathrm{RHS}$ and $\tilde{\Phi}^\mathrm{RHS}$.

## Returns `void`

# Function Description

The `ghl_interpolate_with_cell_centered_BSSN` function computes the elements of `interp_vars` using a cell-centered BSSN metric input. The `metric_stencil` elements requires some auxiliary quantities to be filled, so it is recommended to use the `ghl_initialize_metric` function to fill this struct.
