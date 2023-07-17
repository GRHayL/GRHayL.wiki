# ghl_metric_quantities

```
typedef struct ghl_metric_quantities {
  double lapse, lapseinv, lapseinv2;
  double detgamma, sqrt_detgamma;
  double betaU[3];
  double gammaDD[3][3];
  double gammaUU[3][3];
} ghl_metric_quantities;
```

## Notes
This struct is used for storing the metric data and is required for many GRHayL functions. The core elements are `lapse`, `betaU`, and `gammaDD`. `lapse` is, of course, the lapse variable. `betaU` is a 1D array for the shift. `gammaDD` is a 2D array for the 3D metric $\gamma_{i j}$. This can be used to store different metric types (ADM, BSSN, etc.). It is also used for the metric derivatives for computing RHS quantities.

The remaining auxiliary quantities are automatically computed if the struct data is initialized with [initialize_metric]().