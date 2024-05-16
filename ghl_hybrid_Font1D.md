# ghl_hybrid_Font1D

```c
ghl_hybrid_Font1D(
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

- 1 &rarr; failed to converge

# Function Description

The `ghl_hybrid_Font1D` function uses the method described in Appendix A.4 of [Etienne _et al_](https://arxiv.org/abs/1112.0568v4) to recover the primitive variables from the conservative variables. This method comes from [Font _et al_](https://arxiv.org/abs/gr-qc/9811015v1), which outlines the idea of the method in the text preceeding Eq. 84. This method serves as a backup for very low densities where other hybrid Con2Prim routines might recover a negative pressure. Font1D assumes that $P=P_\mathrm{cold}$ and solves for $\rho$ using an iterative method. So long as the conservatives are physically reasonable ($\rho\_*>0$ and $\tilde{S}\_i \in(-\infty, \infty) $). The return value gives information on the success or failure of the recovery attempt.