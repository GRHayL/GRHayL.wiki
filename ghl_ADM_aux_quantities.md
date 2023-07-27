# ghl_ADM_aux_quantities

```c
typedef struct ghl_ADM_aux_quantities {
  double phi;
  double psi2, psi4, psi4inv;
  double g4DD[4][4],g4UU[4][4];
} ghl_ADM_aux_quantities;
```

## Elements
- phi
  - Type: double
  - Description: the BSSN variable $\phi = \frac{1}{12}\log{g}$
- psi2
  - Type: double
  - Description: the BSSN quantity $\psi^2 = \exp{2\phi}$
- psi4
  - Type: double
  - Description: the BSSN quantity $\psi^4$
- psi4inv
  - Type: double
  - Description: the BSSN quantity $\psi^{-4}$
- g4DD[4][4]
  - Type: double array
  - Description: the 4-metric $g_{\mu\nu}$
- g4UU[4][4]
  - Type: double array
  - Description: the inverse 4-metric $g^{\mu\nu}$

## Notes
This struct stores several auxiliary quantities used in the Con2Prim gem. This can be initialized by using [ghl_compute_ADM_auxiliaries](https://github.com/GRHayL/GRHayL/wiki/ghl_compute_ADM_auxiliaries) function.
