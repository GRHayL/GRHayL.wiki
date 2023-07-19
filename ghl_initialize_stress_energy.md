# ghl_initialize_stress_energy

```
void ghl_initialize_stress_energy(
      const double Ttt,
      const double Ttx, const double Tty, const double Ttz,
      const double Txx, const double Txy, const double Txz,
      const double Tyy, const double Tyz, const double Tzz,
      ghl_stress_energy *restrict Tmunu)
```

## Input Arguments:
- Ttt
  - Type: double
  - Description: stress-energy scalar $T_{t t}$
- Ttx, Tty, Ttz
  - Type: double
  - Description: stress-energy vector $T_{t i}$
- Txx, Txy, Txz, Tyy, Tyz, Tzz
  - Type: double
  - Description: stress-energy tensor $T_{i j}$

## Output Arguments:
- Tmunu
  - Type: pointer to [ghl_stress_energy](https://github.com/GRHayL/GRHayL/wiki/ghl_stress_energy) struct

## Returns `void`

# Function Description

The `ghl_initialize_stress_energy` function takes pointwise information about the stress-energy tensor and uses it to initialize every element of the given `ghl_stress_energy` struct.