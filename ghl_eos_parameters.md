# ghl_eos_parameters

The equation of state (EOS) struct contains many elements because it supports all of the EOSs in `GRHayL`. To make it easier to understand it, the subsections below will focus on elements for each EOS type separately, though all of them are part of the same struct (`ghl_eos_parameters`).

In other words, everything we will discuss in the remaining subsections will be inside the following declaration:

```c
typedef struct ghl_eos_parameters {
  // Contents of subsections go here
} ghl_eos_parameters;
```

For quick navigation, please use the following links:

* [General parameters](ghl_eos_parameters#general-parameters)
* [Hybrid EOS parameters](ghl_eos_parameters#hybrid-eos-parameters)
* [Tabulated EOS parameters](ghl_eos_parameters#tabulated-eos-parameters)

For more information on initializing this struct, see the initialization functions:
* [[ghl_initialize_simple_eos_functions_and_params]]
* [[ghl_initialize_hybrid_eos_functions_and_params]]
* [[ghl_initialize_tabulated_eos_functions_and_params]]

**Note**: we define an EOS type via the following enumeration:

```c
typedef enum {ghl_eos_simple ghl_eos_hybrid, ghl_eos_tabulated} ghl_eos_t;
```

Some functions in `GRHayL` will use variables in this enumeration to determine which EOS is being used. The `simple` EOS is just a special case of the hybrid EOS, so it does not have a special section. This EOS does not have a notion of cold and thermal. There's only a single piece with $\Gamma\_0 = \Gamma\_\mathrm{th}$. The $K$ for the $\Gamma$-law equation cancels out of nearly every equation, so there's no direct dependence on this. The few places that explicitly depend on $K$ by using $P\_\mathrm{cold}$ have special cases added for this EOS.

# General parameters

```c
  ghl_eos_t eos_type;
  double rho_atm, rho_min, rho_max;
  double tau_atm;
  double press_atm, press_min, press_max;
```

## Elements

- eos_type
  - Type: ghl_eos_t
  - Description: type of equation of state
- rho_atm
  - Type: double
  - Description: atmosphere density
- rho_min
  - Type: double
  - Description: minimum allowed density
- rho_max
  - Type: double
  - Description: maximum allowed density
- tau_atm
  - Type: double
  - Description: atmosphere conserved energy variable $\tau$, computed using $\tau_{\rm atm} = \rho_{\rm atm}\epsilon_{\rm atm}$
- press_atm
  - Type: double
  - Description: atmosphere pressure
- press_min
  - Type: double
  - Description: minimum allowed pressure
- press_max
  - Type: double
  - Description: maximum allowed pressure

# Hybrid EOS parameters

```c
  int neos;
  double rho_ppoly[MAX_EOS_PARAMS-1];
  double Gamma_ppoly[MAX_EOS_PARAMS];
  double K_ppoly[MAX_EOS_PARAMS];
  double eps_integ_const[MAX_EOS_PARAMS];
  double Gamma_th;
```

## Elements

- neos
  - Type: int
  - Description: number of piecewise polytrope pieces
- rho_ppoly
  - Type: double[MAX_EOS_PARAMS-1]
  - Description: density divisions for piecewise polytrope (only initialized if `neos>1`)
- Gamma_ppoly
  - Type: double[MAX_EOS_PARAMS]
  - Description: polytropic exponents
- K_ppoly
  - Type: double[MAX_EOS_PARAMS]
  - Description: pressure/density scale factors
- eps_integ_const
  - Type: double[MAX_EOS_PARAMS]
  - Description: integration constants used to compute the specific internal energy, with `eps_integ_const[0] = 0`
- Gamma_th
  - Type: double
  - Description: determines the conversion efficiency of kinetic to thermal energy at shocks via $P = P_\mathrm{cold} + P_\mathrm{th}$ and $P_\mathrm{th} = \bigl(\epsilon - \epsilon_\mathrm{cold}\bigr)\rho\bigl(\Gamma_\mathrm{th}-1\bigr)$.

# Tabulated EOS parameters

```c
  double Y_e_atm, Y_e_min, Y_e_max;
  double T_atm, T_min, T_max;
  double eps_atm, eps_min, eps_max;
  double entropy_atm, entropy_min, entropy_max;
  double root_finding_precision;

  int N_rho, N_T, N_Ye;

  double *restrict table_all;
  double *restrict table_logrho;
  double *restrict table_logT;
  double *restrict table_Y_e;
  double *restrict table_eps;

  double table_rho_min, table_rho_max;
  double table_T_min  , table_T_max;
  double table_Y_e_min , table_Y_e_max;
  double table_P_min  , table_P_max;
  double table_eps_min, table_eps_max;
  double table_ent_min, table_ent_max;

  double energy_shift;
  double temp0, temp1;
  double dlintemp, dlintempi;
  double drholintempi;
  double dlintempyei;
  double drholintempyei;
  double dtemp, dtempi;
  double drho, drhoi;
  double dye, dyei;
  double drhotempi;
  double drhoyei;
  double dtempyei;
  double drhotempyei;
```

## Elements

- Y_e_atm
  - Type: double
  - Description: atmosphere electron fraction
- Y_e_min
  - Type: double
  - Description: minimum allowed electron fraction
- Y_e_max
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
- eps_atm
  - Type: double
  - Description: atmosphere specific internal energy
- eps_min
  - Type: double
  - Description: minimum allowed specific internal energy
- eps_max
  - Type: double
  - Description: maximum allowed specific internal energy
- entropy_atm
  - Type: double
  - Description: atmosphere entropy
- entropy_min
  - Type: double
  - Description: minimum allowed entropy
- entropy_max
  - Type: double
  - Description: maximum allowed entropy
- root_finding_precision
  - Type: double
  - Description: precision of root-finding method used to recover temperature from tabulated quantities
- N_rho
  - Type: int
  - Description: number of density points in the EOS table
- N_T
  - Type: int
  - Description: number of temperature points in the EOS table
- N_Ye
  - Type: int
  - Description: number of electron fraction points in the EOS table
- table_all
  - Type: double *restrict
  - Description: array that stores all of the EOS table data (it is not recommended to access this directly; use the EOS API instead)
- table_logrho
  - Type: double *restrict
  - Description: array containing $\log(\rho)$ for the EOS table (it is not recommended to access this directly; use the EOS API instead)
- table_logT
  - Type: double *restrict
  - Description: array containing $\log(T)$ for the EOS table (it is not recommended to access this directly; use the EOS API instead)
- table_Y_e
  - Type: double *restrict
  - Description: array containing $Y_{\rm e}$ for the EOS table (it is not recommended to access this directly; use the EOS API instead)
- table_eps
  - Type: double *restrict
  - Description: array containing $\log(\epsilon+\epsilon_{0})$ for the EOS table (it is not recommended to access this directly; use the EOS API instead)
- table_rho_min
  - Type: double
  - Description: Minimum density in the table
- table_rho_max
  - Type: double
  - Description: Maximum density in the table
- table_T_min
  - Type: double
  - Description: Minimum temperature in the table
- table_T_max
  - Type: double
  - Description: Maximum temperature in the table
- table_Y_e_min
  - Type: double
  - Description: Minimum electron fraction in the table
- table_Y_e_max
  - Type: double
  - Description: Maximum electron fraction in the table
- table_P_min
  - Type: double
  - Description: Minimum pressure in the table
- table_P_max
  - Type: double
  - Description: Maximum pressure in the table
- table_eps_min
  - Type: double
  - Description: Minimum specific internal energy in the table
- table_eps_max
  - Type: double
  - Description: Maximum specific internal energy in the table
- table_ent_min
  - Type: double
  - Description: Minimum entropy in the table
- table_ent_max
  - Type: double
  - Description: Maximum entropy in the table
- energy_shift
  - Type: double
  - Description: Energy shift added to $\epsilon$ such that the argument of $\log(\epsilon+\epsilon_{0})$ is always positive
- dtemp
  - Type: double
  - Description: $\Delta\log T = \log(T_{1})-\log(T_{0})$
- dtempi
  - Type: double
  - Description: $1/\Delta\log T$
- drho
  - Type: double
  - Description: $\Delta\log\rho = \log(\rho_{1})-\log(\rho_{0})$
- drhoi
  - Type: double
  - Description: $1/\Delta\log\rho$
- dye
  - Type: double
  - Description: $\Delta Y\_{\rm e} = (Y\_{\rm e})\_{1} - (Y\_{\rm e})\_{0}$
- dyei
  - Type: double
  - Description: $1/\Delta Y_{\rm e}$
- drhotempi
  - Type: double
  - Description: $\bigl[\Delta\log\rho\ \Delta\log T\bigr]^{-1}$
- drhoyei
  - Type: double
  - Description: $\bigl[\Delta\log\rho\ \Delta Y_{\rm e}\bigr]^{-1}$
- dtempyei
  - Type: double
  - Description: $\bigl[\Delta\log T\ \Delta Y_{\rm e}\bigr]^{-1}$
- drhotempyei
  - Type: double
  - Description: $\bigl[\Delta\log\rho\ \Delta\log T\ \Delta Y_{\rm e}\bigr]^{-1}$