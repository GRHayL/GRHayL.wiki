# ghl_hybrid_find_polytropic_index

```c
int (*ghl_hybrid_find_polytropic_index)(
      const ghl_eos_parameters *restrict eos,
      const double rho_in)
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

The `ghl_hybrid_find_polytropic_index` function finds and returns the polytropic index $i$ for which

$$
\rho\_{i-1} < \rho\_\mathrm{in} < \rho\_i
$$