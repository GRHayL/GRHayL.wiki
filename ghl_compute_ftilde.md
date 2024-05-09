# ghl_compute_ftilde

```c
void ghl_compute_ftilde(
      const ghl_parameters *restrict params,
      const double pressure[6],
      const double v_flux_dirn[6],
      double ftilde[2])
```

## Input Arguments:
- params
  - Type: `ghl_parameters`*
  - Description: A pointer to a [[ghl_parameters]] struct
- pressure
  - Type: double pressure
  - Description: array containing the 1D stencil for the pressure
- v_flux_dirn
  - Type: double array
  - Description: array containing the 1D stencil for the velocity in the direction of the reconstruction

## Output Arguments:
- ftilde
  - Type: double array
  - Description: array containing the computed $\tilde{f}$ values

## Returns `void`

# Function Description

The `ghl_compute_ftilde` function computes the $\tilde{f}$ values needed for the flattening procedure inside of the PPM reconstruction routine. As with all the reconstruction functions, this function is designed to facilitate the computation of the right and left reconstructed variables for a face instead of a cell. As such, this function computes two values for $\tilde{f}$, one for each side of the face. This 2-element array can then be directly passed to the PPM routine.

This routine uses the GRHayL parameters `ppm_flattening_epsilon`, `ppm_flattening_omega1`, and `ppm_flattening_omega2` stored in the `params` struct. The [[ghl_initialize_params]] function sets these to default values matching [Colella and Woodward](https://www.sciencedirect.com/science/article/abs/pii/0021999184901438), but they can be changed at any time.

The core routine for a single value uses a 5-element stencil of the input values to compute $\tilde{f}$. It also uses the `ppm_flattening` parameters from `params`. This procedure is described in the appendix of the Colella and Woodward from which it originates, but we provide an overview of the implementation here.

To begin, we compute differences and averages of the pressure across the cell:

$$
\begin{aligned}
\Delta P_1 &\equiv P\_{i+1} - P\_{i-1} \\
\Delta P_2 &\equiv P\_{i+2} - P\_{i-2} \\
A_1 &\equiv \frac{P\_{i+1} + P\_{i-1}}{2} \\
A_2 &\equiv \frac{P\_{i+2} + P\_{i-2}}{2}
\end{aligned}
$$

At this point, we introduce protection against numerical round-off issues by setting the difference to zero if it is less than $10^{-15}$.

We also define the ratio of the differences

$$
R_\Delta \equiv \frac{\Delta P_1}{\Delta P_2}
$$

This is set to 1 if $\Delta P_2=0$. Finally, we use these quantities to determine if flattening needs to occur with the triggers

$$
q_2 > \epsilon
$$

$$
q_2 \left( v_{i-1} - v_{i+1} \right) > 0
$$

where

$$
q_2 = \frac{\left| \Delta P_1 \right|}{\min{\left(P\_{i+1}, P\_{i-1}\right)}}
$$

If both of these conditions are met, then there is a shock. In this case, the value of $\tilde{f}$ is given by

$$
\tilde{f} = \min{\left[ 1, \max{\left( 0, q_1 \right)} \right]}
$$

where

$$
q_1 = \omega_2 \left(R_\Delta - \omega_1 \right)
$$

If either condition is false, then there is no shock and thus flattening is unnecessary. Then, the function simply returns zero for $\tilde{f}$.