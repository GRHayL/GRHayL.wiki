# ghl_steepen_var

```c
void ghl_steepen_var(
      const ghl_parameters *restrict params,
      const double rho[5],
      const double P[5],
      const double Gamma_eff,
      double *restrict rhor,
      double *restrict rhol)
```

## Input Arguments:
- rho
  - Type: double array
  - Description: array containing the 1D stencil for the reconstructed variable (normally the density rho)
- pressure
  - Type: double array
  - Description: array containing the 1D stencil for the pressure
- Gamma_eff
  - Type: double
  - Description: the value of Gamma to be used during the steepening procedure
- var_datar
  - Type: double*
  - Description: pointer to the reconstructed value for the right face
- var_datal
  - Type: double*
  - Description: pointer to the reconstructed value for the left face

## Output Arguments:
- var_datar
  - Type: double*
  - Description: reconstructed value for the right side of the face returned via pointer
- var_datal
  - Type: double*
  - Description: reconstructed value for the left side of the face returned via pointer

## Returns `void`

# Function Description

The `ghl_steepen_var` function takes the right and left face values of a variable and applies a steepening algorithm. This is normally used for the density, as the density profile should be narrowed in the presence of the contact discontinuity (see e.g. Appendix I of [Martı́ and Müller](https://www.sciencedirect.com/science/article/pii/S0021999196900017)). To determine if there is a shock that requires steepening, several conditions must be met. The primary equation is eq. 63 from [Martı́ and Müller](https://www.sciencedirect.com/science/article/pii/S0021999196900017)):

$$
\Gamma K_0 \frac{|\rho_{i+1} - \rho_{i-1}|}{\mathrm{min}\left(\rho_{i+1}, \rho_{i-1}\right)} \ge \frac{|P_{i+1} - P_{i-1}|}{\mathrm{min}\left(P_{i+1}, P_{i-1}\right)}
$$

where $\Gamma$ is the Gamma\_eff input variable and $K_0$ is a constant. We also check that the second derivatives of the adjacent points are opposite signs

$$
\left( \rho_{i+2} + \rho_{i} - 2\rho_{i+1} \right) \left( \rho_{i-2} + \rho_{i} - 2\rho_{i-1} \right) <= 0
$$

Finally, we check if the first derivative is a significant fraction of the actual density

$$
|\rho_{i+1} - \rho_{i-1}| \ge \epsilon_0\ \mathrm{min}\left(\rho_{i+1}, \rho_{i-1}\right)
$$

The constants $K_0$, $\epsilon_0$, $\eta_1$, and $\eta_2$ are all changeable by the user, and the [[ghl_initialize_params]] sets these to reasonable default values.