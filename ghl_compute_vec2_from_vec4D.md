# ghl_compute_vec2_from_vec4D

```c
#define ghl_compute_vec2_from_vec4D(g4, vec) \
  (g4[0][0] * vec[0] * vec[0] +        \
   g4[1][1] * vec[1] * vec[1] +        \
   g4[2][2] * vec[2] * vec[2] +        \
   g4[3][3] * vec[3] * vec[3] +        \
   2.0 * (g4[0][1] * vec[0] * vec[1] + \
          g4[0][2] * vec[0] * vec[2] + \
          g4[0][3] * vec[0] * vec[3] + \
          g4[1][2] * vec[1] * vec[2] + \
          g4[1][3] * vec[1] * vec[3] + \
          g4[2][3] * vec[2] * vec[3]))
```

## Input Arguments:
- g4
  - Type: 2D double array
  - Description: a [4][4] array containing the 4-metric
- vec
  - Type: 1D double array
  - Description: a [4] array containing the vector to be squared

## Returns `double`
- returns value of `vec` squared

# Function Description

The `ghl_compute_vec2_from_vec4D` function macro computes the square of a given 4-vector `vec`. The macro should either be given

$v^\alpha$ and $g\_{\alpha \beta}$

or

$v\_\alpha$ and $g^{\alpha \beta}$.