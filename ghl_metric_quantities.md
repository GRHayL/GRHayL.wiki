# ghl_metric_quantities

```c
typedef struct ghl_metric_quantities {
  double lapse, lapseinv, lapseinv2;
  double detgamma, sqrt_detgamma;
  double betaU[3];
  double gammaDD[3][3];
  double gammaUU[3][3];
} ghl_metric_quantities;
```

## Elements
- lapse
  - Type: double
  - Description: the lapse $\alpha$
- betaU[3]
  - Type: double array
  - Description: the shift $\beta^i$
- gammaDD[3][3]
  - Type: double array
  - Description: the 3-metric $\gamma_{i j}$
- gammaUU[3][3]
  - Type: double array
  - Description: the inverse 3-metric $\gamma^{i j}$
- lapseinv
  - Type: double
  - Description: the inverse of the lapse $\alpha^{-1}$
- lapseinv2
  - Type: double
  - Description: the squared inverse of the lapse $\alpha^{-2}$
- detgamma
  - Type: double
  - Description: the determinant of the metric $\gamma$
- sqrt_detgamma
  - Type: double
  - Description: the square root of the determinant of the metric $\sqrt{\gamma}$

## Notes
This struct stores the basic spacetime quantities and some simple derived quantities. The [[ghl_initialize_metric]] function takes the lapse, shift, and metric as inputs and computes all the additional quantities for this struct. Unless the function explicitly expects another metric (e.g. the BSSN metric), the metric is assumed to be the ADM metric.
