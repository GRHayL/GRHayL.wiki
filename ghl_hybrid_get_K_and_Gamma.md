# ghl_hybrid_get_K_and_Gamma

```c
void (*ghl_hybrid_get_K_and_Gamma)(
      const ghl_eos_parameters *restrict eos,
      const double rho_in,
      double *restrict K,
      double *restrict Gamma)
```

## Input Arguments:
- eos
  - Type: ghl_eos_parameters struct*
  - Description: pointer to [[ghl_eos_parameters]] struct
- rho_in
  - Type: double
  - Description: input density

## Output Arguments:
- K
  - Type: double*
  - Description: Polytropic constant $K_i$ value returned via pointer
- Gamma
  - Type: double*
  - Description: Adiabatic index $\Gamma_i$ value returned via pointer

## Returns `void`

# Function Description

The `ghl_hybrid_get_K_and_Gamma` function finds the polytropic index $i$ using [[ghl_hybrid_find_polytropic_index]] and uses it to return the $K_i$ and $\Gamma_i$ that correspond to that part of the piecewise polytrope.