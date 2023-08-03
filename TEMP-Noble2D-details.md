An important note is that both Noble routines expect different variables than the GRHayL primitives. This conversion is done internally, but the relationship is rather simple for $\tilde{D}$ and $\tilde{S}_i$, as it just expects the undensitized variables

$$
D^\mathrm{Noble} \equiv D = \frac{\tilde{D}}{\sqrt{\gamma}}
$$

$$
S_i^\mathrm{Noble} \equiv S_i = \frac{\tilde{S}_i}{\sqrt{\gamma}}
$$

Finally, Noble2D uses the energy variable $u$ instead of $\tilde{\tau}$, which is related to the undensitized conservatives by

$$
U_\mathrm{cons} = -\alpha (\tau + D) + \beta^i S_i
$$

In addition to the conservatives, we need to convert the primitive guesses to Noble's inputs. The density $\rho_b$ is unchanged, but the rest are given by

$$
u = \frac{P}{\Gamma_\mathrm{poly} - 1}
$$

$$
\tilde{u}^i = u^0 (v^i + \beta^i)
$$

where we see that Noble routines use the Valencia velocity $\tilde{u}^i$. The magnetic field is not actually a guess, but an input. Regardless, the magnetic field is converted via

$$
B^i_\mathrm{Noble} \equiv \bar{B}^i = \frac{B^i}{\sqrt{4\pi}}
$$
