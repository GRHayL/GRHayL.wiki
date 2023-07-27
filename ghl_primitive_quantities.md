# ghl_primitive_quantities

```c
typedef struct ghl_primitive_quantities {
  double rho, press, eps;
  double u0, vU[3];
  double BU[3];
  double Y_e, temperature, entropy;
} ghl_primitive_quantities;
```

## Elements
- rho
  - Type: double
  - Description: baryonic density $\rho_b$
- pressure
  - Type: double
  - Description: fluid pressure $P$
- epsilon
  - Type: double
  - Description: TODO $\epsilon$
- u0
  - Type: double
  - Description: 0th component of the 4-velocity $u^0$
- vx, vy, vz
  - Type: double
  - Description: x, y, and z components of the velocity, respectively.
- Bx, By, Bz
  - Type: double
  - Description: x, y, and z components of the magnetic field, respectively.
- entropy
  - Type: double
  - Description:  entropy of the fluid
- Y_e
  - Type: double
  - Description: electron fraction
- temperature
  - Type: double
  - Description: temperature

## Notes
This struct stores the hydrodynamic primitive variables for a gridpoint. The [ghl_initialize_primitives](https://github.com/GRHayL/GRHayL/wiki/ghl_initialize_primitives) function initializes all the elements except for $u0$, which is only needed for functions which compute the stress-energy tensor and conservatives.
