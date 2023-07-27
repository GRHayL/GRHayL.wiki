# ghl_eos_parameters

The equation of state (EOS) struct contains many elements because it supports all of the EOSs in `GRHayL`. To make it easier to understand it, the subsections below will focus on elements for each EOS type separately, though all of them are part of the same struct (`ghl_eos_parameters`).

In other words, everything we will discuss in the remaining subsections will be inside the following declaration:

```c
typedef struct ghl_eos_parameters {
  // Contents of subsections go here
} ghl_eos_parameters;
```

For quick navigation, please use the following links:

* [General parameters](https://github.com/GRHayL/GRHayL/wiki/ghl_eos_parameters#general-parameters)
* [Hybrid EOS parameters](https://github.com/GRHayL/GRHayL/wiki/ghl_eos_parameters#hybrid-eos-parameters)
* [Tabulated EOS parameters](https://github.com/GRHayL/GRHayL/wiki/ghl_eos_parameters#tabulated-eos-parameters)

**Note**: we define an EOS type via the following enumeration:

```c
typedef enum {ghl_eos_hybrid, ghl_eos_tabulated} ghl_eos_t;
```

Some functions in `GRHayL` will use variables in this enumeration to determine which EOS is being used.


# General parameters

```c
  ghl_eos_t eos_type;
  double rho_atm, rho_min, rho_max;
  double tau_atm;
  double press_atm, press_min, press_max;
  double W_max, inv_W_max_squared;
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
- W_max
  - Type: double
  - Description: maximum allowed Lorentz factor $W$
- inv_W_max_squared
  - Type: double
  - Description: auxiliary variable, $1/W_{\rm max}^{2}$.




  //----------- Hybrid Equation of State -----------
  int neos;
  double rho_ppoly[MAX_EOS_PARAMS-1];
  double Gamma_ppoly[MAX_EOS_PARAMS];
  double K_ppoly[MAX_EOS_PARAMS];
  double eps_integ_const[MAX_EOS_PARAMS];
  double Gamma_th;
  //------------------------------------------------

  //---------- Tabulated Equation of State ---------
  double Y_e_atm, Y_e_min, Y_e_max;
  double T_atm, T_min, T_max;
  double eps_atm, eps_min, eps_max;
  double entropy_atm, entropy_min, entropy_max;
  double root_finding_precision;
  double depsdT_threshold;

  // Table size
  int N_rho, N_T, N_Ye;

  // Tabulated quantities
  double *restrict table_all;
  double *restrict table_logrho;
  double *restrict table_logT;
  double *restrict table_Y_e;
  double *restrict table_eps;

  // Table bounds
  double table_rho_min, table_rho_max;
  double table_T_min  , table_T_max;
  double table_Y_e_min , table_Y_e_max;
  double table_P_min  , table_P_max;
  double table_eps_min, table_eps_max;
  double table_ent_min, table_ent_max;

  // Auxiliary variables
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
  //------------------------------------------------

} ghl_eos_parameters;
```