# ghl_return_stress_energy

```c
void ghl_return_stress_energy(
      const ghl_stress_energy *restrict Tmunu,
      double *restrict Ttt, double *restrict Ttx, double *restrict Tty,
      double *restrict Ttz, double *restrict Txx, double *restrict Txy,
      double *restrict Txz, double *restrict Tyy, double *restrict Tyz,
      double *restrict Tzz)
```

## Input Arguments:
- Tmunu
  - Type: pointer to [ghl_stress_energy](https://github.com/GRHayL/GRHayL/wiki/ghl_stress_energy) struct

## Output Arguments:
- Ttt
  - Type: double*
  - Description: pointer to stress-energy scalar
- Ttx, Tty, Ttz
  - Type: double*
  - Description: pointers to stress-energy vector elements
- Txx, Txy, Txz, Tyy, Tyz, Tzz
  - Type: double*
  - Description: pointers to stress-energy tensor elements

## Returns `void`

# Function Description

The `ghl_return_stress_energy` function takes data from the `ghl_stress_energy` struct and unpacks (i.e. copies) the data into the memory locations passed to the function.
