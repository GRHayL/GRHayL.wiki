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

The `ghl_ppm_compute_for_cell_with_steepening` function computes the right and left face values of a cell for a single variable using the piecewise parabolic method (PPM). As this function is nearly identical to [[ghl_ppm_compute_for_cell]], we do not repeat the full discussion of the PPM method here. Instead, we simply discuss the key difference between the functions. This function applies an additional steepening algorithm to the given variable. This is normally used for the density, as the density profile should be narrowed in the presence of the contact discontinuity (see e.g. Appendix I of [Martı́ and Müller](https://www.sciencedirect.com/science/article/pii/S0021999196900017)).

To determine if there is a shock that requires steepening, several conditions must be met. The primary equation is eq. 63 from [Martı́ and Müller](https://www.sciencedirect.com/science/article/pii/S0021999196900017)):

$$
\Gamma K_0 \frac{|\rho_{i+1} - \rho_{i-1}|}{\mathrm{min}\left(\rho_{i+1}, \rho_{i-1}\right)} \ge \frac{|P_{i+1} - P_{i-1}|}{\mathrm{min}\left(P_{i+1}, P_{i-1}\right)}
$$

where $\Gamma$ is the Gamma\_eff input variable and $K_0$ is a constant. We also check that the second derivatives of the adjacent points are opposite signs

$$
\left( \rho_{i+2} + \rho_{i} - 2\rho_{i+1} \right) \left( \rho_{i-2} + \rho_{i} - 2\rho_{i-1} \right) <= 0
$$

The constants $K_0$, $\epsilon$, $\eta_1$, and $\eta_2$ are all changeable by the user, and the [[ghl_initialize_params]] sets these to reasonable default values.