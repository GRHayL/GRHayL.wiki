# ghl_compute_TDNmunu

```c
void ghl_compute_TDNmunu(
      const ghl_metric_quantities *restrict ADM_metric,
      const ghl_ADM_aux_quantities *restrict metric_aux,
      const ghl_primitive_quantities *restrict prims,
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
  - Description: A pointer to a [[ghl_primitive_quantities]] struct. Note that both `prims->eps` and `prims->u0` **must** be valid for this function.

## Output Arguments:
- Tmunu
  - Type: `ghl_stress_energy`*
  - Description: pointer to [[ghl_stress_energy]] struct

## Returns `void`

# Function Description

The `ghl_compute_TDNmunu` function computes $T_{\mu\nu}$:
$$T_{\mu\nu} = \left( \rho\_b h + b^2 \right)u\_\mu u\_\nu + \left( P + \frac{b^2}{2} \right) g\_{\mu\nu} - b_\mu b_\nu$$
where $h$ is the enthalpy
$$h = 1 + \epsilon + \frac{P}{\rho_b}$$
and $b$ is computed using [ghl_compute_smallb_and_b2](https://github.com/GRHayL/GRHayL/wiki/ghl_compute_smallb_and_b2).