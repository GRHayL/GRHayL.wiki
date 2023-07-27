# ghl_compute_vec2_from_vecU

```c
double ghl_compute_vec2_from_vecU(
      const double gammaDD[3][3],
      const double *restrict vecU)
```

## Input Arguments:
- gammaDD
  - Type: 2D double array
  - Description: array containing the 3-metric for computing $v^2$ from $v^i$
- vecU
  - Type: double pointer
  - Description: pointer to a [ghl_ADM_aux_quantities](https://github.com/GRHayL/GRHayL/wiki/ghl_ADM_aux_quantities) struct


## Output Arguments:
- smallb
  - Type: `ghl_stress_energy`*
  - Description: pointer to [ghl_stress_energy](https://github.com/GRHayL/GRHayL/wiki/ghl_stress_energy) struct

## Returns `void`

# Function Description

The `ghl_compute_TDNmunu` function computes $T_{\mu\nu}$:
$$T_{\mu\nu} = \left( \rho\_b h + b^2 \right)u\_\mu u\_\nu + \left( P + \frac{b^2}{2} \right) g\_{\mu\nu} - b_\mu b_\nu$$
where $h$ is the enthalpy
$$h = 1 + \epsilon + \frac{P}{\rho_b}$$
