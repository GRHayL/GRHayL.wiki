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
  - Description: pointer to a double; value set to the reconstructed right face value of $i-\frac{1}{2}$ face
- Ul
  - Type: double*
  - Description: pointer to a double; value set to the reconstructed left face value of $i-\frac{1}{2}$ face

## Returns `void`

# Function Description

The `ghl_minmod_reconstruction` function computes the right and left face values of variable $U$ at the face $i-\frac{1}{2}$ using the `minmod` method. For point $i$, this method chooses the smaller $\Delta U$ between $U_i - U_{i-1}$ and $U_{i+1}-U$ to use to take a half-step backwards to the right face:

$$
U_R = U_i - \frac{\Delta U}{2}
$$

Similarly, the left face `Ul` uses the smaller $\Delta U$ between $U_{i-1} - U_{i-2}$ and $U_{i}-U_{i-1}$ to use to take a half-step forwards to the left face:

$$
U_L = U_{i-1} + \frac{\Delta U}{2}
$$

If the two options of $\Delta U$ are of different sign, then the method sets $\Delta U=0$. The internal selection function `ghl_minmod`
```c
double ghl_minmod(
      const double a,
      const double b)
```
uses the logic
```
         { a if |a| < |b| and ab > 0
result = { b if |b| < |a| and ab > 0
         { 0 if ab <= 0
```
to determine what should be used to approximate $\Delta U$.