# ghl_ppm_reconstruction

```c
void ghl_ppm_reconstruction(
      const double ftilde[2],
      const double var_data[6],
      double *restrict var_datar,
      double *restrict var_datal)
```

## Input Arguments:
- ftilde
  - Type: double array
  - Description: array containing the $\tilde{f}$ values for flattening procedure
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

The `ghl_ppm_reconstruction` function computes the right and left face values of a variable using the piecewise parabolic method (PPM). The returned face depends on the provided stencil. Fore example, providing a data stencil from $(i-3)$ to $(i+2)$ of the cell centers will return the right and left values for the face at $i-\frac{1}{2}$. This involves two calls to [[ghl_ppm_compute_for_cell]], and this function filters the returned data to provide the desired return values. For more detail on the implemented PPM routine, see documentation on the [[ghl_ppm_compute_for_cell]] function.

The input `ftilde` can be computed by using [[ghl_compute_ftilde]], which uses the same stencil range as this function and populates the `ftilde` array with the needed data.