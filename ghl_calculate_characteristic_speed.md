# ghl_calculate_characteristic_speed

```c
void ghl_calculate_characteristic_speed_dirn0(
      ghl_primitive_quantities *restrict prims_r,
      ghl_primitive_quantities *restrict prims_l,
      const ghl_eos_parameters *restrict eos,
      const ghl_metric_quantities *restrict metric_face,
      double *cmin,
      double *cmax)

```

## Input Arguments:
- prims_r
  - Type: `ghl_primitive_quantities`*
  - Description: A pointer to a [[ghl_primitive_quantities]] struct with data for the right side of the cell face
- prims_l
  - Type: `ghl_primitive_quantities`*
  - Description: A pointer to a [[ghl_primitive_quantities]] struct with data for the left side of the cell face
- eos
  - Type: ghl_eos_parameters*
  - Description: pointer to a [[ghl_eos_parameters]] struct
- ADM_metric_face
  - Type: `ghl_metric_quantities`*
  - Description: A pointer to a [[ghl_metric_quantities]] struct containing the ADM metric at the cell face

## Output Arguments:
- cmin
  - Type: double*
  - Description: returned value of characteristic speed $c^{-}$
- cmax
  - Type: double*
  - Description: returned value of characteristic speed $c^{+}$

## Returns `void`

# Function Description

The `ghl_calculate_characteristic_speed` functions compute the characteristic speeds which are needed for to compute the numerical fluxes in both `Flux_Source` and `Induction`. The prototype shown above is for the x direction (`dirn0`), and the other two directions simply change to `dirn1` or `dirn2` for y and z, respectively. These speeds are computed by solving the quadratic equation for $c$ where

$$
a = \left(1-v_{0}^{2}\right)\left(u^{0}\right)^{2} - v_{0}^{2}g^{00}
$$

$$
b = 2v_{0}^{2}g^{i0} - 2u^{i}u^{0}\left(1-v^{2}_{0}\right)
$$

$$
c = \left(1-v_{0}^{2}\right)\left(u^{i}\right)^{2} - v_{0}^{2}g^{ii}
$$

Here, 
$v_\mathrm{A}$ is the Alfvén speed, $c_\mathrm{s}$ the sound speed, and

$$
v_{0}^{2} \equiv \omega^2 k^2 = v_\mathrm{A}^{2} + c_\mathrm{s}^{2}\left(1-v_\mathrm{A}^{2}\right)
$$

Since these calculations take place at the faces, there are two versions of this equation at the face for a total of four solutions. The speed $c^{+}$ is set as the maximum of all four possible values, and $c^{-}$ is set as the minimum. Note that this is not the exact dispersion relation, but a simplified form that approximates the dispersion $\omega$ as only being quadratic in the wave vector $k$.