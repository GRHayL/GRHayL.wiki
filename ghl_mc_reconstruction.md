# ghl_mc_reconstruction

```c
void ghl_mc_reconstruction(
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

The `ghl_mc_reconstruction` function computes the right and left face values of variable $U$ at the face $i-\frac{1}{2}$ using the `monotized central` method. For the right face,
$$
U_R \equiv U_{i+\epsilon-1/2} = U_i - \frac{\Delta U}{2}
$$

where $\Delta U$ is determined by repeated [ghl_minmod](ghl_minmod) function calls. The repeated calls effectively select the smallest magnitude $\Delta U$ from $\frac{1}{2}(U_{i+1} - U_{i-1})$, $2(U_{i} - U_{i-1})$, and $2(U_{i+1}-U_{i})$.

Similarly, the left face `Ul` chooses the smallest magnitude $\Delta U$ from $\frac{1}{2}(U_{i} - U_{i-2})$, $2(U_{i-1} - U_{i-2})$, and $(U_{i}-U_{i-1})$ to compute

$$
U_L \equiv U_{i-\epsilon-1/2} = U_{i-1} + \frac{\Delta U}{2}
$$

If the two options of $\Delta U$ are of different sign, then the method sets $\Delta U=0$, as with `minmod`. The actual value selection is done via the [ghl_minmod](https://github.com/GRHayL/GRHayL/wiki/ghl_minmod) function.