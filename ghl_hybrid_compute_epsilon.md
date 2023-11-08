# ghl_hybrid_compute_epsilon

```c
double (*ghl_hybrid_compute_epsilon)(
      const ghl_eos_parameters *restrict eos,
      const double rho,
      const double press)
```

## Input Arguments:
- eos
  - Type: ghl_eos_parameters struct*
  - Description: pointer to [[ghl_eos_parameters]] struct
- rho
  - Type: double
  - Description: input density
- press
  - Type: double
  - Description: input pressure

## Returns `double`
Returns specific internal energy $\epsilon$

# Function Description

The `ghl_hybrid_compute_epsilon` function computes $P\_\mathrm{cold}$ and $\epsilon\_\mathrm{cold}$ using [[ghl_hybrid_compute_P_cold_and_eps_cold]] and then computes the total specific internal energy

$$
\epsilon = \epsilon\_\mathrm{cold} + \frac{P - P\_\mathrm{cold}}{\rho(\Gamma\_\mathrm{th} - 1)}
$$