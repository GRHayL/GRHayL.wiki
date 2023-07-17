# ghl_initialize_metric

```
void ghl_initialize_metric(
      lapse, betax, betay, betaz,
      gxx, gxy, gxz,
      gyy, gyz, gzz,
      &metric)
```

## Input Arguments:
- lapse
  - Type: double
  - Description: The spacetime quantity $\alpha$
- betax, betay, betaz
  - Type: double
  - Description: The x, y, and z components of the shift, respectively.
- gxx, gxy, gxz, gyy, gyz, gzz
  - Type: double
  - Description: The components of the metric

## Output Arguments:
- metric
  - Type: pointer to [ghl_metric_quantities](https://github.com/GRHayL/GRHayL/wiki/ghl_metric_quantities) struct

## Returns `void`

# Function Description

The `ghl_initialize_metric` function takes pointwise information about the spacetime and uses it to initialize every element of the given `ghl_metric_quantities` struct.