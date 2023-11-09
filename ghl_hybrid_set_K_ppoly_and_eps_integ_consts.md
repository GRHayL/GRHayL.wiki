# ghl_hybrid_set_K_ppoly_and_eps_integ_consts

```c
void (*ghl_hybrid_compute_epsilon)(
      const ghl_eos_parameters *restrict eos)
```

## Input Arguments:
- eos
  - Type: ghl_eos_parameters struct*
  - Description: pointer to [[ghl_eos_parameters]] struct

## Returns `void`

# Function Description

The `ghl_hybrid_set_K_ppoly_and_eps_integ_consts` function computes the polytropic $K_i$ and integration constants $\epsilon_i$ and stores them in the `eos` struct elements. These are only needed if using a multi-piece piecewise polytropic EOS. As this is called by the EOS initialization functions, there is usually no need to call this function directly.

The function uses all the $\rho_i$ and $\Gamma_i$ and $K_0$ to solve for the remaining components. The requirement for $K_i$ is that $P_\mathrm{cold}(\rho)$ is continuous, where

$$
P_\mathrm{cold}(\rho) = K_i \rho^\Gamma_i\ ,\ \ \ \rho_{i-1} <= \rho < \rho_i
$$

The continuity requirement is therefore

$$
K\_i = K\_{i-1} \left[ \mathrm{pow}\left( \rho\_{i-1},\ {\Gamma_{i-1} - \Gamma_i} \right) \right]
$$

The first element $K_0$ is a user input during initialization. For $\epsilon$, we similarly require that

$$
\epsilon\_\mathrm{cold}(\rho) = \frac{K\_i}{\Gamma\_i - 1} \rho^{\Gamma\_i - 1} + \epsilon\_i\ ,\ \ \ \rho_{i-1} <= \rho < \rho_i
$$

be continous, where $\epsilon\_i$ is the integration constant. Then, the recursive relationship is


$$
\epsilon\_i = \epsilon\_{i-1} + \frac{K\_{i-1}}{\Gamma\_{i-1} - 1} \rho\_{i-1}^{\Gamma\_{i-1} - 1} - \frac{K\_i}{\Gamma\_i - 1} \rho\_{i}^{\Gamma\_i - 1}
$$

with $\epsilon\_0 = 0$ such that

$$
\lim_{\rho\rightarrow 0} \epsilon = 0
$$
