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

If all three conditions are met, then we apply the steepening procedure. We start by computing the MC reconstruction with the limited slope. We first compute the slopes using the same prescription as in [[ghl_ppm_compute_for_cell]]:

$$
\begin{aligned}
s\_- &= \mathrm{slope}\\_ \mathrm{limit} \left( U_{i-1} U_{i-2}, U_{i} - U_{i-1} \right) \\
s\_+ &= \mathrm{slope}\\_ \mathrm{limit} \left( U_{i+1} U_{i}, U_{i+2} - U_{i+1} \right)
\end{aligned}
$$

Then, we compute the MC-reconstructed face values

$$
\begin{aligned}
\rho^\mathrm{MC}\_R &= \rho\_{i+1} - \frac{s_+}{2} \\
\rho^\mathrm{MC}\_L &= \rho\_{i-1} + \frac{s_-}{2}
\end{aligned}
$$

We also compute \eta using

$$
\eta = \mathrm{max}\left[0,\ \mathrm{min}\left( 1,\ \eta_1 (\tilde{\eta} - \eta_2) \right) \right]
$$

where

$$
\tilde{\eta} = - \frac{\partial^2 \rho\_+ - \partial^2 \rho\_-}{6\partial \rho}
$$

and

$$
\begin{aligned}
\partial \rho &= \rho_{i+1} - \rho_{i-1} \\
\partial^2 \rho\_+ &= \rho_{i+2} + \rho_{i} - 2\rho_{i+1} \\
\partial^2 \rho\_- &= \rho_{i-2} + \rho_{i} - 2\rho_{i-1}
\end{aligned}
$$

Using these, the steepening procedure is applied to $\rho_R$ and $\rho_L$:

$$
\begin{aligned}
\rho_R &= (1 - \eta) \rho_R + \eta\ \rho^\mathrm{MC}\_R \\
\rho_L &= (1 - \eta) \rho_L + \eta\ \rho^\mathrm{MC}\_L \\
\end{aligned}
$$

The constants $K_0$, $\epsilon_0$, $\eta_1$, and $\eta_2$ are all changeable by the user, and the [[ghl_initialize_params]] sets these to reasonable default values based on the original Colella & Woodward [paper](https://doi.org/10.1016/0021-9991(84)90143-8).