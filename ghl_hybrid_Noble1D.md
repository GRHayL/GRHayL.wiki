# ghl_hybrid_Noble1D

```c
ghl_hybrid_Noble1D(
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
- metric_aux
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

- 0 &rarr; success

- 1 &rarr; initial $v^2 < 0$ with initial primitive guess;

- 2 &rarr; Newton-Raphson solver did not converge to a solution with the given tolerances

- 3 &rarr; Newton-Raphson procedure encountered a numerical divergence (occurrence of "nan" or "+/-inf")

- 4 &rarr; $Z<0$ or $Z>1e20$

- 5 &rarr; v^2 < 0 returned by the Newton-Raphson solver

- 6 &rarr; computed pressure is negative

# Function Description

The `ghl_hybrid_Noble1D` function uses the Noble1D<sub>W</sub>  routine from [Noble _et al_](https://arxiv.org/abs/astro-ph/0512420) to recover the primitive variables from the conservative variables. This method solves for

$$
Z = \rho h
$$

where $h$ is the enthalpy. This is calculated using a one-dimensional Newton-Raphson iterative solver. The return value gives information on the success or failure of the recovery attempt.