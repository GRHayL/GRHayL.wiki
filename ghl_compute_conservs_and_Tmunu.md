# ghl_compute_conservs_and_Tmunu

```c
void ghl_compute_conservs_and_Tmunu(
      const ghl_metric_quantities *restrict ADM_metric,
      const ghl_ADM_aux_quantities *restrict metric_aux,
      const ghl_primitive_quantities *restrict prims,
      ghl_conservative_quantities *restrict cons,
      ghl_stress_energy *restrict Tmunu)
```

## Input Arguments:
- ADM_metric
  - Type: `ghl_metric_quantities`*
  - Description: A pointer to a [[ghl_metric_quantities]] struct containing the ADM metric
- metric_aux
  - Type: `ghl_ADM_aux_quantities`*
  - Description: pointer to a [[ghl_ADM_aux_quantities]] struct
- prims
  - Type: `ghl_primitive_quantities`*
  - Description: A pointer to a [[ghl_primitive_quantities]] struct. Note that both `prims->eps` and `prims->u0` *must* be valid for this function.

## Output Arguments:
- cons
  - Type: `ghl_conservative_quantities`*
  - Description: pointer to [[ghl_conservative_quantities]] struct
- Tmunu
  - Type: `ghl_stress_energy`*
  - Description: pointer to [[ghl_stress_energy]] struct
## Returns `void`

# Function Description

The `ghl_compute_conservs_and_Tmunu` function computes the conservative variables and stress-energy tensor from the primitive variables. The function first computes the enthalpy

$$
h = 1 + \epsilon + \frac{P}{\rho}
$$

and the 4-velocity

$$
u^i = u^0 v^i
$$

where the zeroth component $u^0$ is an expected input `prims->u0`. We then compute $u_\mu$ using `ghl_raise_lower_vector_4D`, followed by $b^\mu$ and $b^2$ using `ghl_compute_smallb_and_b2`. We then compute $b_\mu$ with `ghl_raise_lower_vector_4D`. Now, we have everything we need to compute the conservatives and stress-energy tensor:

$$
\tilde{D} = \alpha\sqrt{\gamma} \rho u^0
$$

$$
\tilde{S_i} = h \rho u_i + \alpha\sqrt{\gamma} \left( u^0 b^2 u_i - b^0 b_i \right)
$$

$$
\tilde{\tau} = \alpha^2 \sqrt{\gamma} \left[  \left( h \rho + b^2 \right) \left(u^0\right)^2 - \frac{P + b^2/2}{\alpha^2} - \left(b^0\right)^2 \right]
$$

We also compute the entropy $S\_\*$ and electron fraction $Y\_\*$ conservatives, since this is usually faster than multiple if statements.

$$
S_* = \alpha\sqrt{\gamma} S u^0
$$

$$
Y_* = \tilde{D} Y
$$

Finally, we compute $T_{\mu\nu}$:

$$
T_{\mu\nu} = \left( h \rho + b^2 \right) u_\mu u_\nu + \left( P + \frac{b^2}{2} \right) g_{\mu\nu} - b_\mu b_\nu
$$