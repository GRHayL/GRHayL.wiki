# ghl_compute_ADM_auxiliaries

```
void ghl_compute_ADM_auxiliaries(
      const ghl_metric_quantities *restrict ADM_metric,
      ghl_ADM_aux_quantities *restrict metric_aux)
```

## Input Arguments:
- ADM_metric
  - Type: *`ghl_metric_quantities`
  - Description: pointer to a [ghl_metric_quantities](https://github.com/GRHayL/GRHayL/wiki/ghl_metric_quantities) struct
- Ttx, Tty, Ttz
  - Type: *`ghl_ADM_aux_quantities`
  - Description: pointer to a [ghl_ADM_aux_quantities]() struct
- Txx, Txy, Txz, Tyy, Tyz, Tzz
  - Type: double
  - Description: stress-energy tensor

## Output Arguments:
- Tmunu
  - Type: pointer to [ghl_stress_energy](https://github.com/GRHayL/GRHayL/wiki/ghl_stress_energy) struct

## Returns `void`

# Function Description

The `ghl_compute_ADM_auxiliaries` function takes pointwise information about the stress-energy tensor and uses it to initialize every element of the given `ghl_stress_energy` struct. This can be used for either $T^{\mu\nu}$ or $T_{\mu\nu}$, as neither this function nor the struct distinguish between raised or lowered indices.