# ghl_ppm_reconstruction_with_steepening

```c
void ghl_ppm_reconstruction_with_steepening(
      const ghl_parameters *restrict params,
      const double pressure[6],
      const double Gamma_eff,
      const double ftilde[2],
      const double var_data[6],
      double *restrict var_datar,
      double *restrict var_datal)
```

## Input Arguments:
- params
  - Type: `ghl_parameters`*
  - Description: A pointer to a [[ghl_parameters]] struct
- pressure
  - Type: double array
  - Description: array containing the 1D stencil for the pressure
- Gamma_eff
  - Type: double
  - Description: the value of Gamma to be used during the steepening procedure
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

The `ghl_ppm_reconstruction_with_steepening` function computes the right and left face values of a variable using the piecewise parabolic method (PPM). The returned face depends on the provided stencil. Fore example, providing a data stencil from $(i-3)$ to $(i+2)$ of the cell centers will return the right and left values for the face at $i-\frac{1}{2}$. This involves two calls to [[ghl_ppm_compute_for_cell_with_steepening]], and this function filters the returned data to provide the desired return values. For more detail on the implemented PPM routine, see documentation on the [[ghl_ppm_compute_for_cell_with_steepening]] function.

This differs from [[ghl_ppm_reconstruction]] by applying an additional steepening algorithm and is normally used for the density reconstruction.