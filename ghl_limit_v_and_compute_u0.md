# ghl_limit_v_and_compute_u0

```c
void ghl_limit_v_and_compute_u0(
      const ghl_eos_parameters *restrict eos,
      const ghl_metric_quantities *restrict ADM_metric,
      ghl_primitive_quantities *restrict prims,
      int *restrict speed_limit)
```

## Input Arguments:
- eos
  - Type: ghl_eos_parameters*
  - Description: pointer to a [ghl_eos_parameters](ghl_eos_parameters) struct
- ADM_metric
  - Type: ghl_metric_quantities*
  - Description: pointer to a [ghl_metric_quantities](https://github.com/GRHayL/GRHayL/wiki/ghl_metric_quantities) struct
- prims
  - Type: ghl_primitive_quantities*
  - Description: pointer to a [ghl_primitive_quantities](https://github.com/GRHayL/GRHayL/wiki/ghl_primitive_quantities) struct

## Output Arguments:

- prims
  - Type: ghl_primitive_quantities*
  - Description: pointer to a [ghl_primitive_quantities](https://github.com/GRHayL/GRHayL/wiki/ghl_primitive_quantities) struct 
- speed_limit
  - Type: int*
  - Description: pointer to integer; set to `1` if the speed limiter is triggered

## Returns `void`

# Function Description:
The `ghl_limit_v_and_compute_u0` function applies a speed limit to $v^i$ based on `params->W_max` and computes `prims->u0`.

Let the maximum Lorenz factor be $W_\mathrm{max} \equiv 1 - \left( 1 - u^\mu u_\mu \right)^{-1/2}$. Then, we want to compute `u0` and
enforce the speed limit. However, GRHayL uses the velocity used by IllinoisGRMHD, which is defined as $v^i = u^i/u^0$ where $u^\mu$ is the 4-velocity. Note that this is different from another common choice of velocity, the Valencia 3-velocity $\tilde{u}^i = (v^i + \beta^i)/\alpha$. We then calculate

$$\Omega = \tilde{u}^i \tilde{u}\_i = \gamma\_{i j} \alpha^{-2} (v^i + \beta^i)(v^j + \beta^j)$$

$$ = \gamma_{ij} \left( u^0 \alpha \right)^{-2} \gamma^{ik} u_k \gamma^{jl} u_l$$

$$ = \gamma\_{j l} \left( u^0 \alpha \right)^{-2} u^j u^l $$

$$ = \left( u^0 \alpha \right)^{-2} (u^0 \alpha - 1)$$

$$1 - \left( u^0 \alpha \right)^{-2}$$

where step 2 comes from Eq. 53 of [Duez _et al._](https://arxiv.org/abs/astro-ph/0503420), and step 4 comes from Eq. 56 of the same paper. The quantity $\Omega$ is conveniently related to both the Lorenz factor and $u^0, giving both of what we want. We first check that

$$\Omega < 1 - W_\mathrm{max}^{-2}$$

If it is not, then we trigger a speed limit by rescaling $\tilde{u}^i$ by
$$\frac{1 - W_\mathrm{max}^{-2}}{\Omega}$$
which is guaranteed to give a velocity that has a sufficiently small Lorenz factor. We recompute $v^i$ from $\tilde{u}^i$ and then compute

$$u^0 = \alpha^{-1} \left( 1 - \Omega \right)^{-1/2}$$
