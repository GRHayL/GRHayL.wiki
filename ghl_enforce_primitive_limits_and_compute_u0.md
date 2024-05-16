# ghl_enforce_primitive_limits_and_compute_u0

```c
bool ghl_enforce_primitive_limits_and_compute_u0(
    const ghl_parameters *restrict params,
    const ghl_eos_parameters *restrict eos,
    const ghl_metric_quantities *restrict ADM_metric,
    ghl_primitive_quantities *restrict prims)
```

## Input Arguments:
- params
  - Type: ghl_parameters*
  - Description: pointer to a [[ghl_parameters]] struct
- eos
  - Type: ghl_eos_parameters*
  - Description: pointer to a [[ghl_eos_parameters]] struct
- ADM_metric
  - Type: `ghl_metric_quantities`*
  - Description: A pointer to a [[ghl_metric_quantities]] struct containing the ADM metric
- prims
  - Type: `ghl_primitive_quantities`*
  - Description: A pointer to a [[ghl_primitive_quantities]] struct

## Output Arguments:
- prims
  - Type: `ghl_primitive_quantities`*
  - Description: A pointer to a [[ghl_primitive_quantities]] struct

## Returns `bool`

Returns whether or not a speed limit was triggered in [[ghl_limit_v_and_compute_u0]].

# Function Description

The `ghl_enforce_primitive_limits_and_compute_u0` function uses the EOS information in `eos` to apply simulation limits to the primitives in `prims`. The exact prescription here depends on the active EOS. Regardless of EOS, the final step uses [[ghl_limit_v_and_compute_u0]] to compute the velocities and the zeroth component of the 4-velocity $u^0$, which is needed to compute $T_{\mu\nu}$ and the conservatives.

## Simple EOS

This EOS just applies the limits given when initialized the `eos` struct. More specifically, it enforces that

$$
\begin{aligned}
\rho\_\mathrm{min} <= &\rho <= \rho\_\mathrm{max} \\
P\_\mathrm{min} <= &P <= P\_\mathrm{max}
\end{aligned}
$$

and then computes $\epsilon$ and $S$.

## Hybrid EOS

This EOS is a more complicated version of the previous and uses the cold pressure computed from the density instead of an explicitly prescribed limit. The density is the same:

$$
\rho\_\mathrm{min} <= \rho <= \rho\_\mathrm{max}
$$

The minimum pressure is just the computed value for $P_\mathrm{cold}$, but the maximum pressure is more complicated. First, we approximate whether we are inside the horizon using the parameter `psi6threshold`:

$$
\mathrm{inhorizon} = \sqrt{\gamma} > \mathrm{psi6threshold}
$$

This is used to set the maximum pressure using

$$
P\_\mathrm{max} = \begin{cases} 
          10^5 P\_\mathrm{cold} \ , & \mathrm{inhorizon\ is\ true} \\
          100 P\_\mathrm{cold} \ , & \mathrm{inhorizon\ is\ false}
       \end{cases}
$$

The pressure ceiling is only applied if both of the following conditions are true

$$
\begin{aligned}
P &> P\_\mathrm{max} \\
\rho > 100 \rho\_\mathrm{atm}\ &\mathrm{OR}\ \mathrm{inhorizon}
\end{aligned}
$$

Finally, $\epsilon$ and $S$ are computed.

## Tabulated EOS

For this case, limits are applied to $\rho$, $Y_e$, and $T$ by using [[ghl_tabulated_enforce_bounds_rho_Ye_T]]. Then, $P$ and $\epsilon$ are computed using [[ghl_tabulated_compute_P_eps_from_T]]. If entropy is being evolved, the $S$ is also computed by instead using the function [[ghl_tabulated_compute_P_eps_S_from_T]].
