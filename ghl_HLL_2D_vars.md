# ghl_HLL_2D_vars

```c
typedef struct ghl_HLL_2D_vars {
  double B1r, B1l;
  double B2r, B2l;
  double c1_min, c1_max;
  double c2_min, c2_max;
  double v1rr, v1rl, v1lr, v1ll;
  double v2rr, v2rl, v2lr, v2ll;
} ghl_HLL_2D_vars;
```

## Notes
This struct is used for computing the flux contributions to $A_i^\mathrm{RHS}$ and contains the input data for the HLL flux. The 1 and 2 portions of the names come from the curl operation which gives the right-hand side. The $r$ and $l$ represent the right/left faces from reconstruction. This is because $A_i$ is staggered, while $B$ and $v$ are not. Thus, we require the reconstructed values at the faces. As an example, the staggered vector potential component $A_z$ lives at $(i+\frac{1}{2},j+\frac{1}{2},k)$. The velocities are generally only known at cell centers, so they must be reconstructed in both the x and y direction to get the value at $(i+\frac{1}{2},+\frac{1}{2},k)$. This leads to the notation for `v1` and `v2`. For this example, `v1rr` is $v^x$ reconstructed at $(i+\frac{1}{2},+\frac{1}{2},k)$, taking the right face of both reconstructions.

This is used for [ghl_HLL_2D_flux_with_Btilde](ghl_HLL_2D_flux_with_Btilde) and [ghl_HLL_2D_flux_with_B](ghl_HLL_2D_flux_with_B), with the B variable being densitized and undensitized, respectively.

**All elements must be filled by the user.**
