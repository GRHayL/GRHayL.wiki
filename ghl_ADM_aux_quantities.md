# ghl_ADM_aux_quantities

```c
typedef struct ghl_ADM_aux_quantities {
  double g4DD[4][4],g4UU[4][4];
} ghl_ADM_aux_quantities;
```

## Elements
- g4DD[4][4]
  - Type: double array
  - Description: the 4-metric $g_{\mu\nu}$
- g4UU[4][4]
  - Type: double array
  - Description: the inverse 4-metric $g^{\mu\nu}$

## Notes
This struct stores the 4-metric and its inverse, which are used in the Con2Prim gem. This can be initialized by using [[ghl_compute_ADM_auxiliaries]] function.