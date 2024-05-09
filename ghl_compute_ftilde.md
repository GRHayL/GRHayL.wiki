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

The core routine for a single value uses a 5-element stencil of the input values to compute $\tilde{f}$. It also uses the `ppm_flattening` parameters from `params`. This procedure is described in the appendix of the Colella and Woodward [paper](https://www.sciencedirect.com/science/article/abs/pii/0021999184901438) from which it originates, but we provide an overview of the implementation here.

To begin, we compute differences and averages of the pressure across the cell
