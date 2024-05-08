# ghl_superbee_reconstruction

```c
void ghl_superbee_reconstruction(
      const double U[4],
      double *restrict Ur,
      double *restrict Ul)
```

## Input Arguments:
- U
  - Type: double array
  - Description: 1D array containing values of variable $U$

## Output Arguments:
- Ur
  - Type: double*
  - Description: pointer to a double; value set to the reconstructed right value the face
- Ul
  - Type: double*
  - Description: pointer to a double; value set to the reconstructed left value the face

## Returns `void`

# Function Description

The `ghl_superbee_reconstruction` function computes the right and left face values of variable $U$ using the `superbee` method.  For example, to reconstruct the values for the face $i-\frac{1}{2}$ , the array $U$ should contain a stencil centered around that face (i.e. values from $i-2$ to $i+1$). For the right side value `Ur`,

$$
U_R \equiv U_{i+\epsilon-1/2} = U_i - \frac{\Delta U}{2}
$$

where $\Delta U$ is determined by using the [[ghl_maxmod]] and [[ghl_minmod]] functions. Specifically, it is computed as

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

Similarly, the left side value `Ul`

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