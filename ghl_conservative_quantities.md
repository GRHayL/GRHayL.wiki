# ghl_conservative_quantities

```c
typedef struct ghl_conservative_quantities {
  double rho, tau, Y_e;
  double SD[3];
  double entropy;
} ghl_conservative_quantities;

```

## Elements
- rho
  - Type: double
  - Description: density $\rho$
- tau
  - Type: double
  - Description: energy variable $\tau$
- SD[3]
  - Type: double
  - Description: momentum variable $S_i$
- entropy
  - Type: double
  - Description:  densitized entropy of the fluid

## Notes
This struct stores the hydrodynamic conservative variables for a gridpoint. The [ghl_initialize_conservatives](https://github.com/GRHayL/GRHayL/wiki/ghl_initialize_conservatives) function initializes all the elements except for `u0`, which is only needed for functions which compute the stress-energy tensor and conservatives.
