# ghl_induction_interp_vars

```c
typedef struct ghl_induction_interp_vars {
  double alpha;
  double alpha_Phi_minus_betaj_A_j;
  double sqrtg_Ai[3];
  double betai[3];
} ghl_induction_interp_vars;

```

## Notes
This struct is used for returning the interpolated data needed to compute $\tilde{\Phi}^\mathrm{RHS}$ and $A_i^\mathrm{RHS}$. `alpha` and `betai` store the interpolated lapse and shift. Note that these are only computed for cell-centered metric interpolators, as these are needed at vertices. `alpha_Phi_minus_betaj_A_j` stores the vertex-centered quantity $\alpha \Phi - \beta^i A_i$, which is the gauge term of $A_i^\mathrm{RHS}$. `sqrtg_Ai` stores $\sqrt{-g} A^i$, which is needed for $\tilde{\Phi}^\mathrm{RHS}$.
