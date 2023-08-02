# ghl_superbee_reconstruction

```c
void ghl_superbee_reconstruction(
      const double U_m2,
      const double U_m1,
      const double U,
      const double U_p1,
      double *restrict Ur,
      double *restrict Ul)
```

## Input Arguments:
- U_m2
  - Type: double
  - Description: value of variable at index $i-2$
- U_m1
  - Type: double
  - Description: value of variable at index $i-1$
- U
  - Type: double
  - Description: value of variable at index $i$
- U_p1
  - Type: double
  - Description: value of variable at index $i+1$

## Output Arguments:
- Ur
  - Type: double*
  - Description: pointer to a double; value set to the reconstructed right face value of $i-\frac{1}{2}$ face
- Ul
  - Type: double*
  - Description: pointer to a double; value set to the reconstructed left face value of $i-\frac{1}{2}$ face

## Returns `void`

# Function Description

The `ghl_superbee_reconstruction` function computes the right and left face values of variable $U$ at the face $i-\frac{1}{2}$ using the `superbee` method. For the right face `Ur`,

$$
U_R \equiv U_{i+\epsilon-1/2} = U_i - \frac{\Delta U}{2}
$$

where $\Delta U$ is determined by using both
[ghl_maxmod](https://github.com/GRHayL/GRHayL/wiki/ghl_maxmod)
and
[ghl_minmod](https://github.com/GRHayL/GRHayL/wiki/ghl_minmod)
functions. Specifically, it is computed as

$$
\Delta U = \mathrm{maxmod}(\sigma_1,\ \sigma_2)
$$

where

$$
\sigma_1 = \mathrm{minmod}\left( U_{i} - U_{i-1},\ 2(U_{i+1} - U_{i}) \right)
$$

and

$$
\sigma_2 = \mathrm{minmod}\left( 2(U_{i} - U_{i-1}),\ U_{i+1} - U_{i} \right)
$$

Similarly, the left face `Ul`

$$
U_L \equiv U_{i-\epsilon-1/2} = U_{i-1} + \frac{\Delta U}{2}
$$

uses

$$
\Delta U = \mathrm{maxmod}(\sigma_1,\ \sigma_2)
$$

where

$$
\sigma_1 = \mathrm{minmod}\left( U_{i-1} - U_{i-2},\ 2(U_{i} - U_{i-1}) \right)
$$

and

$$
\sigma_2 = \mathrm{minmod}\left( 2(U_{i-1} - U_{i-2}),\ U_{i} - U_{i-1} \right)
$$