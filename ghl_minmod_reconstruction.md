# ghl_minmod_reconstruction

```c
void ghl_minmod_reconstruction(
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
  - Description: pointer to a double; value set to the reconstructed right face value of $i-/frac{1}{2}$ face
- Ul
  - Type: double*
  - Description: pointer to a double; value set to the reconstructed left face value of $i-/frac{1}{2}$ face

## Returns `void`

# Function Description

The `ghl_minmod_reconstruction` function computes the right and left face values of variable $U$ at the face $i-/frac{1}{2}$ using the `minmod` method. This method compute


  const double sigma_i   = ghl_minmod(U    - U_m1, U_p1 - U   );
  const double sigma_im1 = ghl_minmod(U_m1 - U_m2, U    - U_m1);

  *Ur = U    - 0.5*sigma_i;
  *Ul = U_m1 + 0.5*sigma_im1;
