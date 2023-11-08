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

## Returns `int`
Returns value of the polytropic index for the given density

# Function Description

The `ghl_hybrid_get_K_and_Gamma` function finds and returns the polytropic index $i$ for which

$$
\rho\_{i-1} < \rho\_\mathrm{in} < \rho\_i
$$