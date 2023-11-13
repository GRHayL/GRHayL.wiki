# ghl_compute_h_and_cs2

```c
void (*ghl_compute_h_and_cs2)(
      const ghl_eos_parameters *restrict eos,
      ghl_primitive_quantities *restrict prims,
      double *restrict h,
      double *restrict cs2);
```

## Input Arguments:
- eos
  - Type: ghl_eos_parameters struct*
  - Description: pointer to [[ghl_eos_parameters]] struct
- prims
  - Type: ghl_primitive_quantities*
  - Description: pointer to a [[ghl_primitive_quantities]] struct

## Output Arguments:
- h
  - Type: double*
  - Description: enthalpy returned via pointer
- cs2
  - Type: double*
  - Description: sound speed squared ($c\_s^2$) returned via pointer

## Returns `void`

# Function Description

The `ghl_compute_h_and_cs2` function computes the enthalpy $h$ and squared sound speed $c\_s^2$ using the input primitives. This function is set by the EOS initialization routines, and the exact behavior of this function depends on which function it aliases.

## Hybrid EOS

First, the cold quantities $P\_\mathrm{cold}$ and $\epsilon\_\mathrm{cold}$ are computed. Then,

$$
\epsilon\_\mathrm{th} = \frac{P - P\_\mathrm{cold}}{\rho \left(\Gamma\_\mathrm{th} - 1 \right)}
$$

is computed and used to calculate the sound speed

$$
c\_s^2 = \frac{1}{h} \left[ \frac{\partial P\_\mathrm{cold}}{\partial \rho} + \epsilon\_\mathrm{th} \Gamma\_\mathrm{th} \left(\Gamma\_\mathrm{th} - 1 \right) \right]
$$

where the derivative term is given by

$$
\begin{align}
\frac{\partial P\_\mathrm{cold}}{\partial \rho} &= \partial\_\rho \left( K \rho^\Gamma \right) \\
&= \Gamma K \rho^{\Gamma-1} \\
&= \frac{\Gamma}{\rho} K \rho^{\Gamma} \\
&= \frac{\Gamma P\_\mathrm{cold}}{\rho} \\
\end{align}
$$

Finally, the enthalpy is simply given by

$$
h = 1 + \epsilon + \frac{P}{\rho}
$$