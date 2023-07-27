# ghl_compute_ADM_auxiliaries

```c
void ghl_compute_ADM_auxiliaries(
      const ghl_metric_quantities *restrict ADM_metric,
      ghl_ADM_aux_quantities *restrict metric_aux)
```

## Input Arguments:
- ADM_metric
  - Type: *`ghl_metric_quantities`
  - Description: pointer to a [ghl_metric_quantities](https://github.com/GRHayL/GRHayL/wiki/ghl_metric_quantities) struct

## Output Arguments:
- metric_aux
  - Type: *`ghl_ADM_aux_quantities`
  - Description: pointer to a [ghl_ADM_aux_quantities](https://github.com/GRHayL/GRHayL/wiki/ghl_ADM_aux_quantities) struct

## Returns `void`

# Function Description

The `ghl_compute_ADM_auxiliaries` function takes a `ghl_metric_quantities` struct with ADM metric data and computes all the elements of the `ghl_ADM_aux_quantities` struct.
