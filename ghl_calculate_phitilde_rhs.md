# ghl_calculate_phitilde_rhs

```c
double ghl_calculate_phitilde_rhs(
      const double dxi[3],
      const double Lorenz_damping_factor,
      const double alpha_interp,
      const double shiftx_interp[5],
      const double shifty_interp[5],
      const double shiftz_interp[5],
      const double sqrtg_Ai_stencil[3][2],
      const double phitilde_stencil[3][5])
```

## Input Arguments:
- dxi
  - Type: double array
  - Description: array of the inverse grid spacing
- Lorenz_damping_factor
  - Type: double
  - Description: sets the damping factor for the generalized Lorenz gauge term in $\tilde{\Phi}^\mathrm{RHS}$
- alpha_interp
  - Type: double
  - Description: value of the lapse at the location of $\tilde{\Phi}$
- shiftx_interp
  - Type: double array
  - Description: this array stores a stencil of $\beta^x$ (on the same grid as $\tilde{\Phi}$) in the x direction from $i-2$ to $i+2$
- shifty_interp
  - Type: double array
  - Description: this array stores a stencil of $\beta^y$ (on the same grid as $\tilde{\Phi}$) in the y direction from $j-2$ to $j+2$
- shiftz_interp
  - Type: double array
  - Description: this array stores a stencil of $\beta^z$ (on the same grid as $\tilde{\Phi}$) in the z direction from $k-2$ to $k+2$
- sqrtg_Ai_stencil
  - Type: 2D double array
  - Description: an array with a stencil of the elements of $\sqrt{-g} A_i$; the first dimension represents the component $i$, and the second dimension represents the stencil. The stencil goes from $i$ to $i+1$ (i.e. $A_x$ has a stencil in the x direction, $A_y$ has a stencil in the y direction, etc.)
- phitilde_stencil
  - Type: 2D double array
  - Description: this array stores 3 different stencils of $\tilde{\Phi}$. The first dimension represents the direction of the stencil (x, y, z), and the second dimension is a stencil from $i-2$ to $i+2$.

## Returns `double`
- returns the value of $\tilde{\Phi}^\mathrm{RHS}$

# Function Description

The `ghl_calculate_phitilde_rhs` function computes

$$
\tilde{\Phi}^\mathrm{RHS} = -\partial\_i \left( \alpha \sqrt{\gamma} A^i - \beta^i\tilde{\Phi} \right) - \lambda \alpha \tilde{\Phi}
$$

using interpolated values of the metric and vector potential. These quantities can be computed using the Induction gem [Interpolators](Induction-Interpolators). The vector potential contribution is just a standard finite difference stencil

$$
-\frac{\alpha\sqrt{\gamma}}{dx^i} \partial_i A^i = \alpha\sqrt{\gamma} \left( \frac{A^1\_{(i,j,k)} - A^1\_{(i+1,j,k)}}{\Delta x^1} + \frac{A^2\_{(i,j,k)} - A^2\_{(i,j+1,k)}}{\Delta x^2} + \frac{A^3\_{(i,j,k)} - A^3\_{(i,j,k+1)}}{\Delta x^3} \right)
$$

while the shift term is instead upwinded in a similar manner to the usual BSSN treatment. For example,

$$
\partial\_1\beta^1\tilde{\Phi} = \begin{cases} 
          \frac{1}{2\Delta x^1} \left( \beta^1\_{(i-2,j,k)}\tilde{\Phi}\_{(i-2,j,k)} - 4\beta^1\_{(i-1,j,k)}\tilde{\Phi}\_{(i-1,j,k)} + 3\beta^1\_{(i,j,k)}\tilde{\Phi}\_{(i,j,k)} \right) \ , & \beta^1\_{(i,j,k)} < 0 \\
          \frac{1}{2\Delta x^1} \left( -\beta^1\_{(i+2,j,k)}\tilde{\Phi}\_{(i+2,j,k)} + 4\beta^1\_{(i+1,j,k)}\tilde{\Phi}\_{(i+1,j,k)} - 3\beta^1\_{(i,j,k)}\tilde{\Phi}\_{(i,j,k)} \right) \ , & \beta^1\_{(i,j,k)} \ge 0
       \end{cases}
$$

The final term arises from the generalized Lorenz gauge, and can be directly computed without any stencils. The quantity $\lambda$ is the input quantity `Lorenz_damping_factor`. To ensure consistency within the code, we recommend using the stored value within an instance of the [[ghl_parameters]] struct.