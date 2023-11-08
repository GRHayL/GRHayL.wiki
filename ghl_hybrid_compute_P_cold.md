# ghl_hybrid_compute_P_cold

```c
void (*ghl_hybrid_compute_P_cold)(
      const ghl_eos_parameters *restrict eos,
      const double rho_in,
      double *restrict P_cold_ptr)
```

## Input Arguments:
- eos
  - Type: ghl_eos_parameters struct*
  - Description: pointer to [[ghl_eos_parameters]] struct
- rho_in
  - Type: double
  - Description: input density

## Output Arguments:
- P_cold_ptr
  - Type: double*
  - Description: P_cold value returned via pointer

## Returns `void`

# Function Description

The `ghl_hybrid_compute_P_cold` function uses [[ghl_hybrid_find_K_and_Gamma]] to find $K_i$ and $\Gamma_i$

and then computes

$$
P\_\mathrm{cold} = K\_i \rho^{\Gamma\_i}
$$