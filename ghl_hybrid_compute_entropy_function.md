# ghl_hybrid_compute_entropy_function

```c
double (*ghl_hybrid_compute_entropy_function)(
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

## Returns `int`
Returns entropy $S$ computed from $\rho$, $P$

# Function Description

The `ghl_hybrid_compute_entropy_function` function finds the polytropic index $i$ using [[ghl_hybrid_find_polytropic_index]] to compute the entropy

$$
S = \frac{P}{\rho^{\Gamma_i - 1}}
$$