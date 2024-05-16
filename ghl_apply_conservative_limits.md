# ghl_apply_conservative_limits

```c
void ghl_apply_conservative_limits(
      const ghl_parameters *restrict params,
      const ghl_eos_parameters *restrict eos,
      const ghl_metric_quantities *restrict ADM_metric,
      const ghl_primitive_quantities *restrict prims,
      ghl_conservative_quantities *restrict cons,
      ghl_con2prim_diagnostics *restrict diagnostics)
```

## Input Arguments:
- params
  - Type: `ghl_parameters`*
  - Description: A pointer to a [[ghl_parameters]] struct
- eos
  - Type: ghl_eos_parameters*
  - Description: pointer to a [[ghl_eos_parameters]] struct
- ADM_metric
  - Type: `ghl_metric_quantities`*
  - Description: A pointer to a [[ghl_metric_quantities]] struct containing the ADM metric
- prims
  - Type: `ghl_primitive_quantities`*
  - Description: A pointer to a [[ghl_primitive_quantities]] struct
- cons
  - Type: `ghl_conservative_quantities`*
  - Description: pointer to [[ghl_conservative_quantities]] struct

## Output Arguments:
- cons
  - Type: `ghl_conservative_quantities`*
  - Description: pointer to [[ghl_conservative_quantities]] struct
- diagnostics
  - Type: `ghl_con2prim_diagnostics`*
  - Description: pointer to [[ghl_con2prim_diagnostics]] struct

## Returns `void`

# Function Description

The `ghl_apply_conservative_limits` function applies limits to $\tilde{\tau}$ and $\tilde{S\_i}$ based on the work by [Faber _et al._](https://journals.aps.org/prd/abstract/10.1103/PhysRevD.76.104021) and [Etienne _et al._](https://journals.aps.org/prd/abstract/10.1103/PhysRevD.85.064029). The diagnostics struct records whether any limits were applied in the `tau_fix` and `Stilde_fix` elements.

The only primitive that needs to be provided is `prims->BU` (this is used before the Con2Prim solver, so $B^i$ is the only available primitive).

## Function Step-by-Step

## Computing Intermediate Quantities

We first compute $\tilde{S}^2$ and $B^2$ using `ghl_compute_vec2_from_vec3D()`. Then, we compute $B\cdot S$, $\hat{B}\cdot S$ and some other intermediate quantities:

$$
\Omega \equiv \mathrm{\texttt{BdotS}} = B^i \tilde{S}_i
$$

$$
\hat{\Omega} \equiv \mathrm{\texttt{hatBdotS}} = \frac{\Omega}{|B|}
$$

$$
W_m \equiv \mathrm{\texttt{Wm}} = \frac{\sqrt{\hat{\Omega}^2 + \rho^2}}{\sqrt{\gamma}}
$$

$$
S_m^2 \equiv \mathrm{\texttt{Sm2}} = \frac{W_m^2 \tilde{S}^2 + \Omega^2 (B^2 + 2 W_m)}{W_m + B^2}
$$

$$
W_\mathrm{min} \equiv \mathrm{\texttt{Wmin}} = \frac{\sqrt{S_m^2 + \rho^2}}{\sqrt{\gamma}}
$$

$$
\mathrm{\texttt{half\\_psi6\\_B2}} = \frac{\sqrt{\gamma}B^2}{2}
$$

$$
\tilde{\tau}_\mathrm{t3} \equiv \mathrm{\texttt{tau\\_fluid\\_term3}} = \frac{B^2 \tilde{S}^2 - \Omega^2}{2 \sqrt{\gamma}\left( W\_\mathrm{min} + B^2\right)^2}
$$

To prevent possible [floating-point underflow](https://en.wikipedia.org/wiki/Arithmetic_underflow) or division by zero errors, we check if $B^2 < 1e-150$. For the case of very small $B$, we compute the previous values using expressions with $B=0$.

## Modifying $\tilde{\tau}$

To start, we enforce that $\tilde{\tau} > \tilde{\tau}_\mathrm{atm}. Then, we apply the limit to $\tilde{\tau}$ with the conditional

$$
\tilde{\tau} < \frac{\psi^6 B^2}{2}
$$

If this condition is met, then we reset $\tilde{\tau}$ to

$$
\tilde{\tau} = \tilde{\tau}_\mathrm{atm} + \frac{\psi^6 B^2}{2}
$$

## Modifying $\tilde{S}_{i}$

The logic for modifying $\tilde{S}\_i$ changes depending on the size of the magnetic field. We simply give the full logic below:

If

$$
B^2 < \frac{P\_\mathrm{atm}}{10^{-32}}
$$

and

$$
\tilde{S}^2 > \tilde{\tau}(\tilde{\tau} + 2\tilde{\tilde{D}})
$$

then

$$
\tilde{S}_i = \tilde{S}_i\sqrt{\frac{\tilde{\tau}(\tilde{\tau} + 2\tilde{D})}{\tilde{S}^2}}
$$

***

If $B$ is not almost zero, then

If

$$
\sqrt{\gamma} > \psi^6_\mathrm{threshold}
$$

then

$$
\tilde{\tau}\_\mathrm{min} = \tilde{\tau} + \frac{\sqrt{\gamma}B^2}{2} + \tilde{\tau}\_\mathrm{t3}
$$

We immediately check the magnitude of this quantity with

$$
\tilde{\tau}\_\mathrm{min} < 1.001 \tilde{\tau}\_\mathrm{atm}
$$

and adjust $\tilde{\tau}\_\mathrm{min}$ and $\tilde{\tau}$ if triggered:

$$
\tilde{\tau}\_\mathrm{min} = 1.001 \tilde{\tau}\_\mathrm{atm}
$$

$$
\tilde{\tau} = \tilde{\tau}\_\mathrm{min} + \frac{\psi^6 B^2}{2} + \tilde{\tau}_\mathrm{t3}
$$

Finally, if

$$
\tilde{S}^2 > \tilde{\tau}\_\mathrm{min}(\tilde{\tau}\_\mathrm{min} + 2\tilde{\tilde{D}})
$$

then

$$
\tilde{S}_i = \tilde{S}_i\sqrt{\frac{\tilde{\tau}\_\mathrm{min}(\tilde{\tau}\_\mathrm{min} + 2\tilde{D})}{\tilde{S}^2}}
$$