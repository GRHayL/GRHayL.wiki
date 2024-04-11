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

The `ghl_ppm_compute_for_cell` function computes the right and left face values of a cell for a single variable using the piecewise parabolic method (PPM). This process occurs in several stages. Before that, it is important to note that this method assumes a uniform grid, and thus all the 'slopes' here do not divide by the grid spacing because it cancels out in the end. Hence, they are technically only differences between grid functions instead of actual approximate slopes.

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
U\_l &= \frac{U\_{i} + U\_{i+1}}{2} + \frac{s\_- - s\_0}{6}
\end{aligned}
$$

This initial value is then flattened using the provided $\tilde{f}$ values

$$
\begin{aligned}
U\_r &= \tilde{f} U\_{i} + U\_{r} \left( 1 - \tilde{f} \right) \\
U\_l &= \tilde{f} U\_{i} + U\_{l} \left( 1 - \tilde{f} \right)
\end{aligned}
$$

After flattening, the values are then monotonized. There are several cases here.

If the face values and cell value are not monotonic (i.e. $(U\_{r} - U\_{i}) (U\_{i} - U\_{l}) <= 0$ ), then both face values are set to the cell value

$$
U\_{r} = U\_{l} = U\_i
$$

Otherwise, we compute the slope from the faces

$$
\Delta U = U\_{r} - U\_{l}
$$

and also multiply this by the slope of the cell value and the average of the faces

$$
U\_\mathrm{temp} = \Delta U \left( U\_i - \frac{U\_{r} + U\_{l}}{2} \right)
$$

Then, we check if $U\_\mathrm{temp}$ is too large with respect to $\Delta U$. For positive slopes, the trigger is

$$
U\_\mathrm{temp} > \frac{\left(\Delta U\right)^2}{6}
$$

and results in setting the face values to

$$
\begin{aligned}
U\_r &= U\_r \\
U\_l &= 3U\_{i} - 2U\_{r}
\end{aligned}
$$

Similarly, the trigger for negative slopes is

$$
U\_\mathrm{temp} < -\frac{\left(\Delta U\right)^2}{6}
$$

and results in setting the face values to

$$
\begin{aligned}
U\_r &= 3U\_{i} - 2U\_{l} \\
U\_l &= U\_l
\end{aligned}
$$

If none of these are triggered, then we directly use the values of $U\_r$ and $U\_l$.