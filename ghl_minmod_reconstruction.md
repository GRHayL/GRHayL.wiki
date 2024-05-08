# ghl_minmod_reconstruction

```c
void ghl_minmod_reconstruction(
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
  - Description: pointer to a double; value set to the reconstructed right value of the face
- Ul
  - Type: double*
  - Description: pointer to a double; value set to the reconstructed left value of the face

## Returns `void`

# Function Description

The `ghl_minmod_reconstruction` function computes the right and left face values of variable $U$ using the `minmod` method. For example, to reconstruct the values for the face $i-\frac{1}{2}$ , the array $U$ should contain a stencil centered around that face (i.e. values from $i-2$ to $i+1$). This method chooses the smaller $\Delta U$ between $U_i - U_{i-1}$ and $U_{i+1}-U$ to use to take a half-step backwards to the right side:

$$
U_R \equiv U_{i+\epsilon-1/2} = U_i - \frac{\Delta U}{2}
$$

Similarly, the left face `Ul` uses the smaller $\Delta U$ between $U_{i-1} - U_{i-2}$ and $U_{i}-U_{i-1}$ to use to take a half-step forwards to the left side:

$$
U_L \equiv U_{i-\epsilon-1/2} = U_{i-1} + \frac{\Delta U}{2}
$$

If the two options of $\Delta U$ are of different sign, then the method sets $\Delta U=0$. The actual value selection is done via the [[ghl_minmod]] function.