# ghl_raise_lower_vector_4D

```c
static inline void ghl_raise_lower_vector_4D(
      const double g4[][4],
      const double vec[4],
      double vec_inv[4])
```

## Input Arguments:
- g4
  - Type: 2D double array
  - Description: a [4][4] array containing the 4-metric
- vec
  - Type: 1D double array
  - Description: a [4] array containing the vector to be inverted

## Output Arguments:
- vec_inv
  - Type: 1D double array
  - Description: the inverse of input vector `vec`

## Returns `void`

# Function Description

The `ghl_raise_lower_vector_4D` function computes the inverse of a given 4-vector `vec`. This works for either raising or lowering, as the input metric determines which is taking place. The function should either be given

$v^\alpha$ and $g\_{\alpha \beta}$ to compute $v\_\beta$

or

$v\_\alpha$ and $g^{\alpha \beta}$ to compute $v^\beta$.