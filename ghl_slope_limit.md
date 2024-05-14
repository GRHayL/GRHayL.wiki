# ghl_slope_limit

```c
double ghl_slope_limit(
      const double dU,
      const double dUp1)
```

## Input Arguments:
- dU
  - Type: double
  - Description: value of the difference $U_{i} - U_{i-1}$
- dUp1
  - Type: double
  - Description: value of the difference $U_{i+1} - U_{i}$

## Output Arguments:
- var_datar
  - Type: double*
  - Description: reconstructed value for the right side of the face returned via pointer
- var_datal
  - Type: double*
  - Description: reconstructed value for the left side of the face returned via pointer

## Returns `double`
Returns value of the limited slope at point $i$.

# Function Description

The `ghl_slope_limit` function computes the derivative at a point while limiting the slope by comparing the first and second order derivatives. The core algorithm is quite simple, though we expand it here for more detailed explanations. This method comes from equation 60 of [Martı́ and Müller](https://www.sciencedirect.com/science/article/pii/S0021999196900017). We first compute the first order derivative

$$
\begin{aligned}
\Delta U &= \frac{dU + dUp1}{2} \\
         &= \frac{U_{i} - U_{i-1} + U_{i+1} - U_{i}}{2} \\
         &= \frac{U_{i+1} - U_{i-1}}{2}
\end{aligned}
$$

Then, we determine the correct sign of the derivative using

$$
(0 < \Delta U) - (\Delta U < 0)
$$

This expression will give -1 if the slope is negative, +1 if it is positive, and 0 if it is neither. Then, we compute the magnitude of the slope with the expression

$$
\mathrm{min}\left[ |\Delta U| , 2 \mathrm{min}\left( |dU| , |dUp1| \right) \right]
$$

This operation takes the minimum of the 3 derivatives, thereby limiting the slope.

