# ghl_compute_ftilde

```c
void ghl_compute_ftilde(
      const ghl_parameters *restrict params,
      const double pressure[6],
      const double v_flux_dirn[6],
      double ftilde[2])
```

## Input Arguments:
- var_data
  - Type: double array
  - Description: array containing the 1D stencil for the variable to be reconstructed
- var_data
  - Type: double array
  - Description: array containing the 1D stencil for the variable to be reconstructed

## Output Arguments:
- ftilde
  - Type: double array
  - Description: array containing the $\tilde{f}$ values for flattening procedure

## Returns `void`

# Function Description

The `ghl_ppm_reconstruction` function computes the right and left face values of a variable using the piecewise parabolic method (PPM). The returned face depends on the provided stencil. Fore example, providing a data stencil from $(i-3)$ to $(i+2)$ of the cell centers will return the right and left values for the face at $i-\frac{1}{2}$. This involves two calls to [[ghl_ppm_compute_for_cell]], and this function filters the returned data to provide the desired return values. For more detail on the implemented PPM routine, see documentation on the [[ghl_ppm_compute_for_cell]] function.

The input `ftilde` can be computed by using [[ghl_compute_ftilde]], which uses the same stencil range as this function and populates the `ftilde` array with the needed data.