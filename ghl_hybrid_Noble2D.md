# ghl_hybrid_Noble2D

```c
ghl_hybrid_Noble2D(
      const ghl_parameters *restrict params,
      const ghl_eos_parameters *restrict eos,
      const ghl_metric_quantities *restrict ADM_metric,
      const ghl_ADM_aux_quantities *restrict metric_aux,
      const ghl_conservative_quantities *restrict cons_undens,
      ghl_primitive_quantities *restrict prims,
      ghl_con2prim_diagnostics *restrict diagnostics)
```

## Input Arguments:
- params
  - Type: `ghl_parameters`*
  - Description: A pointer to a [[ghl_parameters]] struct
- eos
  - Type: ghl_eos_parameters*
  - Description: pointer to a [[ghl_eos_parameters]] struct
- ADM_metric
  - Type: `ghl_metric_quantities`*
  - Description: A pointer to a [[ghl_metric_quantities]] struct containing the ADM metric
- ADM_metric
  - Type: `ghl_ADM_aux_quantities`*
  - Description: A pointer to a [[ghl_ADM_aux_quantities]] struct
- cons_undens
  - Type: `ghl_conservative_quantities`*
  - Description: A pointer to a [[ghl_conservative_quantities]] struct containing undensitized conservatives
- prims
  - Type: `ghl_primitive_quantities`*
  - Description: A pointer to a [[ghl_primitive_quantities]] struct containing an initial guess

## Output Arguments:
- prims
  - Type: `ghl_primitive_quantities`*
  - Description: A pointer to a [[ghl_primitive_quantities]] struct containing the recovered primitives
- diagnostics
  - Type: `ghl_con2prim_diagnostics`*
  - Description: pointer to [[ghl_con2prim_diagnostics]] struct

## Returns `int`

Returns success/failure mode of the Con2Prim routine:

- 0 -> success

- 1 -> initial $v^2 < 0$ with initial primitive guess;

- 2 -> Newton-Raphson solver did not converge to a solution with the
                 given tolerances

- 3 -> Newton-Raphson procedure encountered a numerical divergence
                 (occurrence of "nan" or "+/-inf")

- 4 -> $Z<0$ or $Z>1e20$
- 5 -> v^2 < 0 returned by the Newton-Raphson solver

- 6 -> computed pressure is negative

# Function Description

The `ghl_hybrid_Noble2D` function uses the Noble2D routine from [Noble _et al_](https://arxiv.org/abs/astro-ph/0512420) to recover the primitive variables from the conservative variables. The variables this method solves for are

$$
\tilde{v}^2 \equiv \tilde{u}^2/\gamma^2
$$

and

$$
Z = \rho h
$$

where $\tilde{u}^i$ is the Valencia velocity and $h$ is the enthalpy. These are calculated using a two-dimensional Newton-Raphson iterative solver. The return value gives information on the success or failure of the recovery attempt.