# ghl_initialize_simple_eos_functions_and_params

```c
void ghl_initialize_simple_eos_functions_and_params(
      const double rho_atm,
      double rho_min,
      double rho_max,
      const double press_atm,
      double press_min,
      double press_max,
      const double Gamma,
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
- press_atm
  - Type: double
  - Description: atmosphere pressure
- press_min
  - Type: double
  - Description: minimum allowed pressure
- press_max
  - Type: double
  - Description: maximum allowed pressure
- Gamma
  - Type: double
  - Description: polytropic exponent

## Output Arguments:
- eos
  - Type: pointer to [[ghl_eos_parameters]] struct

## Returns `void`

# Function Description

The `ghl_initialize_simple_eos_functions_and_params` function initializes the given [[ghl_eos_parameters]] struct to the `simple` EOS type with the given parameters. This automatically sets $K=1$ and $\Gamma\_0 = \Gamma\_\mathrm{th}$ to reduce equations to the desired EOS. This uses the [[ghl_initialize_eos_functions]] and [[ghl_initialize_simple_eos]] functions.