# ghl_initialize_hybrid_eos

```c
void ghl_initialize_hybrid_eos(
      const double rho_atm,
      double rho_min,
      double rho_max,
      const int neos,
      const double *restrict rho_ppoly,
      const double *restrict Gamma_ppoly,
      const double K_ppoly0,
      const double Gamma_th,
      ghl_eos_parameters *restrict eos)
```

## Input Arguments:
- rho_atm
  - Type: double
  - Description: atmosphere density
- rho_min
  - Type: double
  - Description: minimum allowed density
- rho_max
  - Type: double
  - Description: maximum allowed density
- neos
  - Type: int
  - Description: number of piecewise polytrope pieces. Currently, the code supports up to a maximum of 10 pieces.
- rho_ppoly
  - Type: double[neos-1]
  - Description: density divisions for piecewise polytrope (only used if `neos>1`)
- Gamma_ppoly
  - Type: double[neos]
  - Description: polytropic exponents
- K_ppoly0
  - Type: double
  - Description: pressure/density scale factor for the first polytropic piece
- Gamma_th
  - Type: double
  - Description: determines the conversion efficiency of kinetic to thermal energy at shocks via $P = P_\mathrm{cold} + P_\mathrm{th}$ and $P_\mathrm{th} = \bigl(\epsilon - \epsilon_\mathrm{cold}\bigr)\rho\bigl(\Gamma_\mathrm{th}-1\bigr)$.

## Output Arguments:
- eos
  - Type: pointer to [[ghl_eos_parameters]] struct

## Returns `void`

# Important Note

For users wishing to set up the EOS completely and not manually set up the EOS or call their own EOS functions, using the `ghl_initialize_hybrid_eos_functions_and_params` function is strongly recommended.

# Function Description

The `ghl_initialize_hybrid_eos` function initializes the given [[ghl_eos_parameters]] struct to the hybrid EOS type with the given parameters. The floor and ceiling on the density can be disabled by setting them to negative values. The scale factors for pieces after the first are automatically computed and stored. Additionally, atmospheric values, floors and ceilings for other variables are computed using the corresponding densities.