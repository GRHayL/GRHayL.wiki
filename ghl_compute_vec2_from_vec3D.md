# ghl_compute_vec2_from_vec3D

```c
#define ghl_compute_vec2_from_vec3D(gamma, vec) \
  (gamma[0][0] * vec[0] * vec[0] +        \
   gamma[1][1] * vec[1] * vec[1] +        \
   gamma[2][2] * vec[2] * vec[2] +        \
   2.0 * (gamma[0][1] * vec[0] * vec[1] + \
          gamma[0][2] * vec[0] * vec[2] + \
          gamma[1][2] * vec[1] * vec[2]))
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

The `ghl_compute_vec2_from_vec3D` function macro computes the square of a given 3-vector `vec`. The macro should either be given

$v^i$ and $\gamma\_{i j}$

or

$v\_i$ and $\gamma^{i j}$