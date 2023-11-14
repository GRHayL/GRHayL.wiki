# ghl_ppm

```c
void ghl_ppm(
      const ghl_parameters *restrict params,
      const double rho[6],
      const double pressure[6],
      const double var_data[][6],
      const int num_vars,
      const double v_flux_dirn[6],
      const double Gamma_eff,
      double *restrict rhor,
      double *restrict rhol,
      double *restrict pressr,
      double *restrict pressl,
      double *restrict var_datar,
      double *restrict var_datal)
```

## Input Arguments:
- params
  - Type: `ghl_parameters`*
  - Description: A pointer to a [[ghl_parameters]] struct
- rho
  - Type: double array
  - Description: array containing the 1D stencil for density
- pressure
  - Type: double array
  - Description: array containing the 1D stencil for pressure
- var_data
  - Type: 2D double array
  - Description: array containing the 1D stencil for all additional reconstructed variables
- num_vars
  - Type: int
  - Description: number of additional variables
- v_flux_dirn
  - Type: array
  - Description: array containing the 1D stencil for the velocity in the direction of the reconstruction (e.g. $v^x$ when reconstructing in the $x$ direction)
- Gamma_eff
  - Type: double
  - Description: value of $\Gamma \equiv \left( \frac{\partial P}{\partial \rho}|_s \right) \frac{\rho}{P}$ used for shock detection

## Output Arguments:
- rhor
  - Type: double*
  - Description: reconstructed density for the right side of the face returned via pointer
- rhol
  - Type: double*
  - Description: reconstructed density for the left side of the face returned via pointer
- pressr
  - Type: double*
  - Description: reconstructed pressure for the right side of the face returned via pointer
- pressl
  - Type: double*
  - Description: reconstructed pressure for the left side of the face returned via pointer
- var_datar
  - Type: double array
  - Description: array containing the reconstructed values for the right side of the face for additional variables
- var_datal
  - Type: double array
  - Description: array containing the reconstructed values for the left side of the face for additional variables

## Returns `void`

# Function Description

The `ghl_ppm` function computes the right and left face values of $\rho$, $P$, and any other variables passed in via `var_data` using the piecewise parabolic method (PPM). For each reconstructed variable, the function expects a data stencil from $(i-3)$ to $(i+2)$ of the cell centers and returns the right and left values for the face at $i-\frac{1}{2}$. This involves two calls to [[ghl_ppm_Ur_Ul]], and this function filters the returned data to provide the desired return values. For more detail on the implemented PPM routine, see documentation on the [[ghl_ppm_Ur_Ul]] function.