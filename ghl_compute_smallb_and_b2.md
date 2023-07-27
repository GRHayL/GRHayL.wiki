# ghl_compute_smallb_and_b2

```c
void ghl_compute_smallb_and_b2(
      const ghl_metric_quantities *restrict ADM_metric,
      const ghl_primitive_quantities *restrict prims,
      const double uDN[4],
      double smallb[4],
      double *restrict smallb2)
```

## Input Arguments:
- ADM_metric
  - Type: `ghl_metric_quantities`*
  - Description: A pointer to a [ghl_metric_quantities](https://github.com/GRHayL/GRHayL/wiki/ghl_metric_quantities) struct containing the ADM metric
- prims
  - Type: `ghl_primitive_quantities`*
  - Description: A pointer to a [ghl_primitive_quantities](https://github.com/GRHayL/GRHayL/wiki/ghl_primitive_quantities) struct
- uDN
  - Type: double array
  - Description: the lowered 4-velocity $u_\mu$

## Output Arguments:
- smallb
  - Type: double array
  - Description: the vector $b^mu$
- smallb2
  - Type: double*
  - Description: pointer to a double; set to $b^2$

## Returns `void`

# Function Description

The `ghl_compute_smallb_and_b2` function computes the quantity $b^\mu$ and its square using equations from [Duez _et al_](https://arxiv.org/abs/astro-ph/0503420v2). The 0th component is computed using Eqs. 23 and 31:
$$b^t = \frac{u_i B^i}{\sqrt{4\pi}}$$

The spatial components are computed using Eq. 24
$$b^i = \frac{1}{\sqrt{4\pi}} B^i_u$$
$$= \frac{1}{u^0 \sqrt{4\pi}} \left( B^i/\alpha + B^0_u u^i \right)$$
$$= \frac{1}{u^0 \sqrt{4\pi}} \left( B^i/\alpha + \sqrt{4\pi} b^t u^i \right)$$
$$= \frac{1}{\alpha u^0 \sqrt{4\pi}} \left( B^i + \alpha \sqrt{4\pi} b^t u^i \right)$$
$$= \frac{1}{\alpha \sqrt{4\pi}} \left( B^i/u^0 + \alpha \sqrt{4\pi} b^t u^i/u^0 \right)$$
$$= \frac{1}{\alpha \sqrt{4\pi}} \left( B^i/u^0 + \alpha \sqrt{4\pi} b^t v^i \right)$$
$$= \frac{B^i}{\alpha u^0 \sqrt{4\pi}} + b^t v^i$$

Then, we compute $b^2$ with
$$b^2 = g_{\mu\nu}$$
$$= g\_{tt}\left(b^t\right)^2 + g\_{xx}\left(b^x\right)^2 + g\_{yy}\left(b^y\right)^2 + g\_{zz}\left(b^z\right)^2 + 2\left(g\_{ti} b^t b^i + g\_{xy} b^x b^y + g\_{xz} b^x b^z + g\_{yz} b^y b^z\right)$$
$$= \left( -\alpha^2 + \gamma\_{i j} \beta^i \beta^j \right) \left(b^t\right)^2 + \gamma\_{i j} b^i b^j + 2 g\_{t i} b^t b^i$$
$$= -\left( \alpha b^t \right)^2 + \gamma\_{i j} \beta^i \beta^j \left(b^t\right)^2 + \gamma\_{i j} b^i b^j + 2 b^t (\gamma\_{i j}\beta^j) b^i$$
$$= -\left( \alpha b^t \right)^2 + \gamma\_{i j} \left( \beta^i \beta^j \left(b^t\right)^2 + b^i b^j + 2 b^t \beta^j b^i \right)$$
$$= -\left( \alpha b^t \right)^2 + \gamma\_{i j} \left(b^i + b^t\beta^i\right) \left(b^j + b^t\beta^j\right)$$
