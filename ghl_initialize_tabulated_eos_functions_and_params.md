# ghl_initialize_tabulated_eos_functions_and_params

```c
void ghl_initialize_tabulated_eos_functions_and_params(
      const char *table_filepath,
      const double rho_atm,
      const double rho_min,
      const double rho_max,
      const double Ye_atm,
      const double Ye_min,
      const double Ye_max,
      const double T_atm,
      const double T_min,
      const double T_max,
      ghl_eos_parameters *restrict eos)
```

## Input Arguments:
- table_filepath
  - Type: char pointer
  - Description: pointer to the path name of the EOS table
- rho_atm
  - Type: double
  - Description: atmosphere density
- rho_min
  - Type: double
  - Description: minimum allowed density
- rho_max
  - Type: double
  - Description: maximum allowed density
- Ye_atm
  - Type: double
  - Description: atmosphere electron fraction
- Ye_min
  - Type: double
  - Description: minimum allowed electron fraction
- Ye_max
  - Type: double
  - Description: maximum allowed electron fraction
- T_atm
  - Type: double
  - Description: atmosphere temperature
- T_min
  - Type: double
  - Description: minimum allowed temperature
- T_max
  - Type: double
  - Description: maximum allowed temperature

## Output Arguments:
- eos
  - Type: pointer to [[ghl_eos_parameters]] struct

## Returns `void`

# Function Description

The `ghl_initialize_tabulated_eos_functions_and_params` function initializes the given [[ghl_eos_parameters]] struct to the tabualted EOS type with the given parameters. This uses the [[ghl_initialize_eos_functions]] and [[ghl_initialize_tabulated_eos]] functions.