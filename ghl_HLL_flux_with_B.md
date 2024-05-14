# ghl_HLL_flux_with_B

```c
double ghl_HLL_flux_with_B(
      const double psi6,
      const ghl_HLL_vars *restrict vars)
```

## Input Arguments:
- psi6
  - Type: double
  - Description: The spacetime quantity $\psi^6 = \sqrt{\gamma}$ at the gridpoint of $A_i$
- vars
  - Type: `ghl_HLL_vars`*
  - Description: A pointer to a [[ghl_HLL_vars]] struct. This contains the reconstructed values for the velocities, $B$ field, and characteristic speeds.

## Returns `double`
- $A_i$ RHS from fluxes

# Function Description

The `ghl_HLL_flux_with_B` function computes the right-hand side for a single direction of $A_i$ using the undensitized magnetic field $B$. The specific direction $i$ is based on the data in [[ghl_HLL_vars]]. 

Since filling this struct is less trivial than for most functions, we give a specific example assuming that we are calculating the $A_z$ term. In this case,

$$
v1 = v_x
$$

$$
v2 = v_y
$$

$$
B1 = B_\mathrm{stagger}^x
$$

$$
B2 = B_\mathrm{stagger}^y
$$

That is to say, all the "1" variables are the $x$ components, and the "2" variables are the $y$ components. Since the velocities are cell-centered--which we can refer to as having index $(i, j, k)$--they need to be computed at the correct index for $A_i$ (staggered in perpendicular directions). Generally, the hydrodynamic variables cannot simply be interpolated to due the possible presence of shocks. As such, these quantities are reconstructed to faces. Thus, we have a left and right value for a given point. The velocities have to be reconstructed twice, leading to four values.

|  $A_i^\mathrm{RHS}$ Direction  |  $v$ Reconstructed in  | $B1$ reconstructed in  | $B_2$ reconstructed in  |
|:-----------------:|:-------------:|:-----------:|:-----------:|
|         x         | y, z | z | y |
|         y         | z, x | x | z |
|         z         | x, y | y | x |

The evolution equation for $A_i$ is given by

$$
\frac{d}{dt} A\_i = - E\_i
$$

where these quantities must be evaluated at the staggered gridpoints. To do this, we use the HLL flux from equation 44 of [Del Zanna et al](https://arxiv.org/abs/astro-ph/0210618):

$$
\begin{aligned}
E^\mathrm{HLL}\_3 = &\frac{c^+\_1 c^-\_1}{c\_1^\mathrm{sum}} \left( B^R\_2 - B^R\_2 \right) - \frac{c^+\_2 c^-\_2}{c\_2^\mathrm{sum}} \left( B^R\_1 - B^R\_1 \right) \\
&+ \frac{1}{c\_1^\mathrm{sum} c\_2^\mathrm{sum}}\left( c^+\_1 c^+\_2 E^{LL}\_3 + c^+\_1 c^-\_2 E^{LR}\_3 + c^-\_1 c^+\_2 E^{RL}\_3 + c^-\_1 c^-\_2 E^{RR}\_3 \right)
\end{aligned}
$$

where $c_i^\pm$ represents the characteristic speeds returned by the [[ghl_calculate_characteristic_speed]] functions and $c_i^\mathrm{sum}$ is given by

$$
c\_i^\mathrm{sum} \equiv c^+\_i + c^-\_i
$$

The number subscripts represent spatial coordinates ${x,y,z}$, which for the characteristic speeds correspond to the direction of the reconstruction from which these are taken. For example, $c_2$ is computed using the primitives reconstructed in the $y$ direction.

The $R$ and $L$ superscripts refer to the right/left reconstructed values for an edge. As discussed before, the velocities have to be reconstructed twice, and so we have to list the superscript for each reconstruction. This is used to compute $E$, leading the the notation in the equation above.

Recall from the [gem guide](https://github.com/GRHayL/GRHayL/wiki/Induction-Gem-Guide) that $A_i$ is densitized. Due to this, the equation is multiplied by a factor of $\sqrt{\gamma}$ to convert $B^i$ to $\tilde{B}^i$. Additionally, we know that e.g.

$$
E^{LR}\_3 = - \left( v^1\_{LR} B^2\_R - v^2\_{LR} B^1\_R \right)
$$

which fully defines our prescription for computing the flux contributions to the RHS of $A_i$.