# ghl_stress_energy

```c
typedef struct ghl_stress_energy {
  double T4[4][4];
} ghl_stress_energy;
```

## Elements
- T4[4][4]
  - Type: double array
  - Description: the stress-energy tensor

## Notes
This struct is used to store the stress-energy tensor. It can represent $T^{\mu\nu}$ or $T_{\mu\nu}$ depending on the data used to initialize it. Functions taking this struct as an argument specify whether they expect raised or lowered indices. All elements of the array can be initialized by using the [ghl_initialize_stress_energy](https://github.com/GRHayL/GRHayL/wiki/ghl_initialize_stress_energy) function.
