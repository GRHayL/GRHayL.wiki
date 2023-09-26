# ghl_enforce_detgtij_and_initialize_ADM_metric

```c
void ghl_enforce_detgtij_and_initialize_ADM_metric(
      const double lapse,
      const double betax,
      const double betay,
      const double betaz,
      const double gxx,
      const double gxy,
      const double gxz,
      const double gyy,
      const double gyz,
      const double gzz,
      ghl_metric_quantities *restrict ADM_metric)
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
  - Type: pointer to [[ghl_metric_quantities]] struct

## Returns `void`

# Function Description

As with [[ghl_initialize_metric]], the `ghl_enforce_detgtij_and_initialize_ADM_metric` function takes pointwise information about the spacetime and uses it to initialize every element of the given [[ghl_metric_quantities]] struct. It also computes all the additional struct elements which are derived from these inputs.

However, this function takes the additional steps of ensuring that the metric is conformally flat by computing the BSSN metric and enforcing that the determinant is 1. It then computes the ADM metric from the resulting BSSN metric.
