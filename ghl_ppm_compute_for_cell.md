# ghl_ppm_compute_for_cell

```c
void ghl_ppm_compute_for_cell(
      const double ftilde,
      const double U[5],
      double *restrict Ur_ptr,
      double *restrict Ul_ptr)
```

## Input Arguments:
- pressure
  - Type: double array
  - Description: array containing the 1D stencil for the pressure
- Gamma_eff
  - Type: double
  - Description: the value of Gamma to be used during the reconstruction
- var_data
  - Type: double array
  - Description: array containing the 1D stencil for the variable to be reconstructed

## Output Arguments:
- var_datar
  - Type: double*
  - Description: reconstructed value for the right side of the face returned via pointer
- var_datal
  - Type: double*
  - Description: reconstructed value for the left side of the face returned via pointer

## Returns `void`

# Function Description

The `ghl_ppm_compute_for_cell` function computes the right and left face values of a cell for a single variable using the piecewise parabolic method (PPM). This process occurs in several stages.

First, we use the slope limiter to compute the limited slopes for various stencil combinations. The [[ghl_slope_limit]] function handles the individual slope limits, and we compute the following arguments:

$$
\begin{aligned}
s\_- &= \mathrm{slope}\\_ \mathrm{limit} \left( U_{i-1} U_{i-2}, U_{i} - U_{i-1} \right) \\
s\_0 &= \mathrm{slope}\\_ \mathrm{limit} \left( U_{i} U_{i-1}, U_{i+1} - U_{i} \right) \\
s\_+ &= \mathrm{slope}\\_ \mathrm{limit} \left( U_{i+1} U_{i}, U_{i+2} - U_{i+1} \right)
\end{aligned}
$$

These slopes are then used to compute the face values for the cell using

$$
\begin{aligned}
U\_r &= \frac{U\_{i-1} + U\_{i}}{2} + \frac{s\_0 - s\_+}{6} \\
U\_r &= \frac{U\_{i} + U\_{i+1}}{2} + \frac{s\_- - s\_0}{6}
\end{aligned}
$$

This initial value is then flattened using the provided $\tilde{f}$ values

$$
\begin{aligned}
U\_r &= \tilde{f} U\_{i} + U_{r} \left( 1 - \tilde{f} \right) \\
U\_l &= \tilde{f} U\_{i} + U_{l} \left( 1 - \tilde{f} \right)
\end{aligned}
$$