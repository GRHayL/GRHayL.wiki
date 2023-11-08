# ghl_hybrid_compute_P_cold_and_eps_cold

```c
void (*ghl_hybrid_compute_P_cold_and_eps_cold)(
      const ghl_eos_parameters *restrict eos,
      const double rho_in,
      double *restrict P_cold_ptr,
      double *restrict eps_cold_ptr)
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
  - Description: cold pressure returned via pointer
- eps_cold_ptr
  - Type: double*
  - Description: cold specific internal energy returned via pointer

## Returns `void`

# Function Description

The `ghl_hybrid_compute_P_cold_and_eps_cold` function finds the polytropic index $i$ using [[ghl_hybrid_find_polytropic_index]] and computes

$$
P\_\mathrm{cold} = K\_i \rho^{\Gamma\_i}
$$

and

$$
\epsilon\_\mathrm{cold} = \frac{P\_\mathrm{cold}}{\rho (\Gamma\_i - 1)} + \epsilon_i
$$

where $\epsilon_i$ is the $\epsilon$ integration constant computed by [[ghl_hybrid_set_K_ppoly_and_eps_integ_consts]] during EOS initialization.