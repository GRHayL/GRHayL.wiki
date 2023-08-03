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
  - Description: A pointer to a [ghl_parameters](https://github.com/GRHayL/GRHayL/wiki/ghl_parameters) struct
- eos
  - Type: ghl_eos_parameters*
  - Description: pointer to a [ghl_eos_parameters](https://github.com/GRHayL/GRHayL/wiki/ghl_eos_parameters) struct
- ADM_metric
  - Type: `ghl_metric_quantities`*
  - Description: A pointer to a [ghl_metric_quantities](https://github.com/GRHayL/GRHayL/wiki/ghl_metric_quantities) struct containing the ADM metric
- prims
  - Type: `ghl_primitive_quantities`*
  - Description: A pointer to a [ghl_primitive_quantities](https://github.com/GRHayL/GRHayL/wiki/ghl_primitive_quantities) struct
- cons
  - Type: `ghl_conservative_quantities`*
  - Description: pointer to [ghl_conservative_quantities](https://github.com/GRHayL/GRHayL/wiki/ghl_conservative_quantities) struct

## Output Arguments:
- cons
  - Type: `ghl_conservative_quantities`*
  - Description: pointer to [ghl_conservative_quantities](https://github.com/GRHayL/GRHayL/wiki/ghl_conservative_quantities) struct
- diagnostics
  - Type: `ghl_con2prim_diagnostics`*
  - Description: pointer to [ghl_con2prim_diagnostics](https://github.com/GRHayL/GRHayL/wiki/ghl_con2prim_diagnostics) struct

## Returns `void`

# Function Description

The `ghl_apply_conservative_limits` function applies limits to $\tilde{\tau}$ and $\tilde{S\_i}$ based on the TODO.

The only primitive that needs to be provided is `prims->BU` (this is used before the Con2Prim solver, so $B^i$ is the only available primitive).

## Function Step-by-Step

## Computing Magnetic Quantities: $\bar{B}^{i}$, $\bar{B}_{i}$, $\bar{B}^{2}$, and $\bar{B}$

We first set

$$\boxed{\bar{B}^{i} = \frac{B^{i}}{\sqrt{4\pi}}}$$

and

$$
\boxed{
\begin{matrix}
\bar{B}\_{x} = \gamma\_{xx}\bar{B}^{x} + \gamma\_{xy}\bar{B}^{y} + \gamma\_{xz}\bar{B}^{z}\\
\bar{B}\_{y} = \gamma\_{yx}\bar{B}^{x} + \gamma\_{yy}\bar{B}^{y} + \gamma\_{yz}\bar{B}^{z}\\
\bar{B}\_{z} = \gamma\_{zx}\bar{B}^{x} + \gamma\_{zy}\bar{B}^{y} + \gamma\_{zz}\bar{B}^{z}
\end{matrix}
}\ ,
$$

then

$$
\bar{B}^{2} \equiv B_{i}B^{i} \implies \boxed{\bar{B}^{2} = B_{x}B^{x} + B_{y}B^{y} + B_{z}B^{z}}\ ,
$$

and finally

$$
\boxed{\bar{B} \equiv \sqrt{\bar{B}^{2}}}\ .
$$

Following this, we compute $\bar{B}\cdot S$, $\hat{\bar{B}}\cdot S$ and some other intermediate quantities:

$$
\Omega \equiv \mathrm{\texttt{BbardotS}} = \bar{B}^i \tilde{S}_i
$$

$$
\hat{\Omega} \equiv \mathrm{\texttt{hatBbardotS}} = \frac{\Omega}{|\bar{B}|}
$$

$$
W_m \equiv \mathrm{\texttt{Wm}} = \frac{\sqrt{\hat{\Omega}^2 + \rho^2}}{\sqrt{\gamma}}
$$

$$
S_m^2 \equiv \mathrm{\texttt{Sm2}} = \frac{W_m^2 \tilde{S}^2 + \Omega^2 (\bar{B}^2 + 2 W_m)}{W_m + \bar{B}^2}
$$

$$
W_\mathrm{min} \equiv \mathrm{\texttt{Wmin}} = \frac{\sqrt{S_m^2 + \rho^2}}{\sqrt{\gamma}}
$$

$$
\aleph \equiv \mathrm{\texttt{half\\_psi6\\_Bbar2}} = \frac{\sqrt{\gamma}\bar{B}^2}{2}
$$

$$
\tau_\mathrm{fluid} \equiv = \mathrm{\texttt{tau\\_fluid\\_min}} = \frac{\bar{B}^2 \tilde{S}^2 - \Omega^2}{2 \sqrt{\gamma}\left( W\_\mathrm{min} + \bar{B}^2\right)^2}
$$

This section is written to prevent [floating-point underflow](https://en.wikipedia.org/wiki/Arithmetic_underflow), so we check if $B^2 < 1e-150$. For the case of very small $B$, we compute the previous values using expressions with $B=0$.

## Modifying $\tilde{\tau}$

Now, we apply the fix to $\tilde{\tau}$ with the conditional

$$
\tilde{\tau} < \frac{\psi^6 \bar{B}^2}{2}
$$

If this condition is met, then we reset $\tilde{\tau}$ to

$$
\tilde{\tau} = \tilde{\tau}_\mathrm{atm} \frac{\psi^6 \bar{B}^2}{2}
$$

## Modifying $\tilde{S}_{i}$

The logic for modifying $\tilde{S}_i$ changes depending on the size of the magnetic field. If $\bar{B}^2 < \frac{P_\mathrm{atm}}{10^{32}}$, then we check if $\tilde{S}^2 > \tilde{\tau}(\tilde{\tau} + 2\tilde{D})$. If it is, then we set

$$
\tilde{S}_i = 
$$