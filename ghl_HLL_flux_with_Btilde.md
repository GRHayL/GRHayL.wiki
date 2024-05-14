# ghl_HLL_flux_with_Btilde

```c
double ghl_HLL_flux_with_Btilde(
      const ghl_HLL_vars *restrict vars)
```

## Input Arguments:
- vars
  - Type: `ghl_HLL_vars`*
  - Description: A pointer to a [[ghl_HLL_vars]] struct. This contains the reconstructed values for the velocities, $\tilde{B}$ field, and characteristic speeds.

## Returns `double`
- $A_i$ RHS from fluxes

# Function Description

The `ghl_HLL_flux_with_Btilde` function computes the right-hand side for a single direction of $A_i$ using the densitized magnetic field $\tilde{B}$. The specific direction $i$ is based on the data in [[ghl_HLL_vars]].

Since filling this struct is less trivial than for most functions, we give a specific example assuming that we are calculating the $A_z$ term. In this case,

$$
v1 = v_x
$$

$$
v2 = v_y
$$

$$
B1 = \tilde{B}_\mathrm{stagger}^x
$$

$$
B2 = \tilde{B}_\mathrm{stagger}^y
$$

That is to say, all the "1" variables are the $x$ components, and the "2" variables are the $y$ components. Since the velocities are cell-centered---which we can refer to as having index $(i, j, k)$---they need to be computed at the correct index for $A_i$ (staggered in perpendicular directions). Generally, the hydrodynamic variables cannot simply be interpolated to due the possible presence of shocks. As such, these quantities are reconstructed to faces. Thus, we have a left and right value for a given point. The velocities have to be reconstructed twice, leading to four values.

|  $A_i^\mathrm{RHS}$ Direction  |  $v$ Reconstructed in  | $B1$ reconstructed in  | $B_2$ reconstructed in  |
|:-----------------:|:-------------:|:-----------:|:-----------:|
|         x         | y, z | z | y |
|         y         | z, x | x | z |
|         z         | x, y | y | x |

The full RHS expression is given in the description for [[ghl_HLL_flux_with_B]] and is not duplicated here. The only difference is that the explicit $\psi^6$ terms in those equations are absorbed into $\tilde{B}^i$, simplifying the equations.