# ghl_ppm_compute_for_cell_with_steepening

```c
void ghl_ppm_compute_for_cell_with_steepening(
      const ghl_parameters *restrict params,
      const double pressure[5],
      const double Gamma_eff,
      const double ftilde,
      const double U[5],
      double *restrict Ur_ptr,
      double *restrict Ul_ptr)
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
- U
  - Type: double array
  - Description: array containing the 1D stencil for the variable to be reconstructed

## Output Arguments:
- Ur_ptr
  - Type: double*
  - Description: reconstructed value for the right face returned via pointer
- Ul_ptr
  - Type: double*
  - Description: reconstructed value for the left face returned via pointer

## Returns `void`

# Function Description

The `ghl_ppm_compute_for_cell_with_steepening` function computes the right and left face values of a cell for a single variable using the piecewise parabolic method (PPM). As this function is nearly identical to [[ghl_ppm_compute_for_cell]], we do not repeat the full discussion of the PPM method here. Instead, we simply discuss the key difference between the functions. This function applies an additional steepening algorithm to the given variable. This is normally used for the density, as the density profile should be narrowed in the presence of the contact discontinuity (see e.g. Appendix I of [Martı́ and Müller](https://www.sciencedirect.com/science/article/pii/S0021999196900017)). This procedure is implemented via the [[ghl_steepen_var]] function.