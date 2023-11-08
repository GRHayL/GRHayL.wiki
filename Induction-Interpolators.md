# Interpolators

To compute $A_i^\mathrm{RHS}$ and $\tilde{\Phi}^\mathrm{RHS}$, several quantities need to be interpolated to the grid locations of these variables. The full list of options is provided below. Note that we define "cell-centered" as being the grid containing the hydrodynamic quantities, and "vertex-centered" as the fully staggered grid with respect to the cell grid. GRHayL does not know the actual nature of the grid, so these are merely conventions for simplifying dicussions of the various staggered variables in the Induction gem.
* [ghl_interpolate_with_cell_centered_ADM](ghl_interpolate_with_cell_centered_ADM)
* [ghl_interpolate_with_cell_centered_BSSN](ghl_interpolate_with_cell_centered_BSSN)
* [ghl_interpolate_with_vertex_centered_ADM](ghl_interpolate_with_vertex_centered_ADM)

## Notes

When computing the right-hand sides for the scalar and vector potentials, one needs to carefully consider the location that various quantities exist. There are several groups of variables: hydrodynamic variables, spacetime variables, $A_i$, and $\Phi$. The hydrodynamic quantities are normally cell-centered, while $\Phi$ is vertex-centered. $A_i$ is on staggered grids. Depending on the infrastructure/code, the metric could be cell-centered or vertex-centered. Note that we define the centering based on where the hydrodynamic variables are. That is to say, if the spacetime is evolved on the same grid as the hydrodynamic variables, this is referred to as a cell-centered spacetime. To summarize,

|  Variable  | x centering | y centering | z centering |
|:-----:|:------:|:------:|:------:|
| hydro  |  cell  |  cell  |  cell  |
| $A_x$  |  cell  | vertex | vertex |
| $A_y$  | vertex |  cell  | vertex |
| $A_z$  | vertex | vertex |  cell  |
| $\Phi$ | vertex | vertex | vertex |
| metric | varies | varies | varies |

To compute $A_i^\mathrm{RHS}$, we want to compute

$$
\alpha \Phi - \beta^j A_j
$$

For $\tilde{\Phi}^\mathrm{RHS}$, we want to compute

$$
\tilde{\Phi}^\mathrm{RHS} = -\partial\_i \left( \alpha \sqrt{\gamma} A^i - \beta^i\tilde{\Phi} \right) - \lambda \alpha \tilde{\Phi}
$$

We can divide the needed interpolations into two categories: cell-centered spacetime and vertex-centered spacetime. For both, we need to compute $\alpha \Phi - \beta^j A_j$ and $\sqrt{-g} A^i$ by interpolating to various grid centerings

|  Interpolated Quantity  | x centering | y centering | z centering |
|:-----:|:------:|:------:|:------:|
| $\alpha \Phi - \beta^j A_j$  |  vertex  |  vertex  |  vertex  |
| $\sqrt{-g} A^x$  |  cell  | vertex | vertex |
| $\sqrt{-g} A^y$  | vertex |  cell  | vertex |
| $\sqrt{-g} A^z$  | vertex | vertex |  cell  |

For a cell-centered spacetime, we also need to interpolate the lapse and shift to vertices for $\tilde{\Phi}^\mathrm{RHS}$.
