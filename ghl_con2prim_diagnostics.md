# ghl_con2prim_diagnostics

```c
typedef struct ghl_con2prim_diagnostics {
  bool tau_fix;
  bool Stilde_fix;
  bool speed_limited;
  ghl_con2prim_method_t which_routine;
  bool backup[3];
  int n_iter;
} ghl_con2prim_diagnostics;
```

## Notes
The `ghl_con2prim_diagnostics` struct is used to collect diagnostic data from within the con2prim routines. The `tau_fix` and `Stilde_fix` elements are used in [[ghl_apply_conservative_limits]], and they are set to `true` if any limits are applied to that conservative variable. Similarly, `speed_limited` stores whether velocities were speed limited at any point in the Con2Prim routine(s) or in [[ghl_enforce_primitive_limits_and_compute_u0]].

`which_routine` stores the last Con2Prim routine which ran, and `backup` stores whether the given backup was used while using [[ghl_con2prim_multi_method]]. These allow the user is using multiple backups and wants to know which routines are failing or how many times backups are being used.

Finally, `n_iter` stores how many iterations the iterative solver needed to find the solution.