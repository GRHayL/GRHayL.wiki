# ghl_initialize_params

```c
void ghl_initialize_params(                     
      const ghl_con2prim_method_t main_routine,                   
      const ghl_con2prim_method_t backup_routine[3],
      const bool evolve_entropy,
      const bool evolve_temp,
      const bool calc_prim_guess,
      const double psi6threshold,
      const bool Cupp_Fix,
      const double Lorenz_damping_factor,
      ghl_parameters *restrict params)
```

## Input Arguments:
- main_routine
  - Type: int
  - Description: selects the primary conservative-to-primitive routine for `ghl_con2prim_multi_method` function; options are limited to the `ghl_con2prim_method_t` enum
- backup_routine[3]
  - Type: int array
  - Description: selects backup conservative-to-primitive routines for `ghl_con2prim_multi_method` function; up to 3 backups can be selected, with no backup being -1; options are limited to the `ghl_con2prim_method_t` enum
- evolve_entropy
  - Type: bool
  - Description: bool with `true` activating entropy evolution code
- evolve_temp
  - Type: bool
  - Description: bool with `true` activating temperature evolution code
- calc_prim_guess
  - Type: bool
  - Description: sets whether the provided `ghl_primitive_quantities` struct contains an initial Con2Prim guess for the 'ghl_con2prim_multi_method` function
- psi6threshold
  - Type: double
  - Description: upper limit of $\psi^6$ above which the limits on conservatives and primitives are adjusted
- Cupp_fix
  - Type: bool
  - Description: skips error with `Noble` Con2Prim routines
- Lorenz_damping_factor
  - Type: bool
  - Description: sets the damping factor for the Lorenz gauge term in $\tilde{\Phi}^\mathrm{RHS}$

## Output Arguments:
- params
  - Type: pointer to [ghl_parameters](https://github.com/GRHayL/GRHayL/wiki/ghl_parameters) struct

## Returns `void`

# Function Description

The `ghl_initialize_params` function sets all the elements of the `ghl_parameters` struct based on the inputs. These are used to control the behavior of various aspects of the GRHayL library.
