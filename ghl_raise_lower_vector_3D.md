# ghl_raise_lower_vector_3D

```c
static inline void ghl_raise_lower_vector_3D(
      const double gamma[][3],
      const double vec[3],
      double vec_inv[3])
```

## Input Arguments:
- gamma
  - Type: 2D double array
  - Description: a [3][3] array containing the 3-metric
- vec
  - Type: 1D double array
  - Description: a [3] array containing the vector to be inverted

## Output Arguments:
- vec_inv
  - Type: 1D double array
  - Description: the inverse of input vector `vec`

## Returns `void`

# Function Description

The `ghl_raise_lower_vector_3D` function computes the inverse of a given 3-vector `vec`. This works for either raising or lowering, as the input metric determines which is taking place. The function should either be given

$v^i$ and $\gamma\_{i j}$ to compute $v\_j$

or

$v\_i$ and $\gamma^{i j}$ to compute $v^j$.