# ghl_compute_vec2_from_vec4D

```c
static inline double ghl_compute_vec2_from_vec4D(
      const double g4[][4],
      const double vec[4])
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

The `ghl_compute_vec2_from_vec4D` function computes the square of a given 4-vector `vec`. The function should either be given

$v^\alpha$ and $g\_{\alpha \beta}$

or

$v\_\alpha$ and $g^{\alpha \beta}$.