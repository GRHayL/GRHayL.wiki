# ghl_compute_vec2_from_vec3D

```c
static inline double ghl_compute_vec2_from_vec3D(
      const double gamma[][3],
      const double vec[3])
```

## Input Arguments:
- gamma
  - Type: 2D double array
  - Description: a [3][3] array containing the 3-metric
- vec
  - Type: 1D double array
  - Description: a [3] array containing the vector to be squared

## Returns `double`
- returns value of `vec` squared

# Function Description

The `ghl_compute_vec2_from_vec3D` function computes the square of a given 3-vector `vec`. The function should either be given

$v^i$ and $\gamma\_{i j}$

or

$v\_i$ and $\gamma^{i j}$