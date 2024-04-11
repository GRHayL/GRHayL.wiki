# ghl_initialize_params

```c
void ghl_initialize_params(                     
      const ghl_con2prim_method_t main_routine,                   
      const ghl_con2prim_method_t backup_routine[3],
      const bool evolve_entropy,
      const bool evolve_temp,
      const bool calc_prim_guess,
      const double psi6threshold,
      const bool ignore_negative_pressure,
      const double max_Lorentz_factor,
      const double Lorenz_damping_factor,
      ghl_parameters *restrict params)
```

## Input Arguments:
- main_routine
  - Type: int
  - Description: selects the primary conservative-to-primitive routine for [[ghl_con2prim_multi_method]] function; options are limited to the `ghl_con2prim_method_t` enum
- backup_routine[3]
  - Type: int array
  - Description: selects backup conservative-to-primitive routines for [[ghl_con2prim_multi_method]] function; up to 3 backups can be selected, with no backup being -1; options are limited to the `ghl_con2prim_method_t` enum
- evolve_entropy
  - Type: bool
  - Description: bool with `true` activating entropy evolution code
- evolve_temp
  - Type: bool
  - Description: bool with `true` activating temperature evolution code
- calc_prim_guess
  - Type: bool
  - Description: sets whether the provided [[ghl_primitive_quantities]] struct contains an initial Con2Prim guess for the [[ghl_con2prim_multi_method]] function
- psi6threshold
  - Type: double
  - Description: upper limit of $\psi^6$ above which the limits on conservatives and primitives are adjusted
- ignore_negative_pressure
  - Type: bool
  - Description: skips error code 5 from `Noble` Con2Prim routines
- max_Lorentz_factor
  - Type: double
  - Description: maximum allowed Lorenz factor $W$ in the simulation
- Lorenz_damping_factor
  - Type: bool
  - Description: sets the damping factor for the Lorenz gauge term in $\tilde{\Phi}^\mathrm{RHS}$

## Output Arguments:
- params
  - Type: pointer to fully initialized [[ghl_parameters]] struct

## Returns `void`

# Function Description

The `ghl_initialize_params` function sets all the elements of the [[ghl_parameters]] struct based on the inputs. These are used to control the behavior of various aspects of the GRHayL library. In addition to the input parameters, several others are set to their defaults.

The Con2Prim parameters are set to the defaults of
$$\mathrm{con2prim\\_max\\_iterations}   = 30$$
$$\mathrm{ccon2prim\\_solver\\_tolerance} = 1e-10$$

The PPM reconstruction parameters are set to the defaults of
$$\mathrm{ppm\\_flattening\\_epsilon} = 0.33$$
$$\mathrm{ppm\\_flattening\\_omega1}  = 0.75$$
$$\mathrm{ppm\\_flattening\\_omega2}  = 10.0$$
$$\mathrm{ppm\\_shock\\_k0}           = 0.1$$
$$\mathrm{ppm\\_shock\\_eta1}         = 20.0$$
$$\mathrm{ppm\\_shock\\_eta2}         = 0.05$$
$$\mathrm{ppm\\_shock\\_epsilon}      = 0.01$$
which come from the original Colella and Woodward [paper](https://www.sciencedirect.com/science/article/abs/pii/0021999184901438?via%3Dihub).

