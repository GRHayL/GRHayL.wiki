# ghl_parameters

```c
typedef struct ghl_parameters {
  ghl_con2prim_method_t main_routine, backup_routine[3];
  bool evolve_entropy;
  bool evolve_temp;
  bool calc_prim_guess;
  double psi6threshold;
  bool Cupp_Fix;
  double Lorenz_damping_factor;
} ghl_parameters;
```

## Elements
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

## Notes
This struct stores basic GRHayL parameters for controlling evolution. The [ghl_initialize_params](https://github.com/GRHayL/GRHayL/wiki/ghl_initialize_params) function fills all these elements with the input arguments.
