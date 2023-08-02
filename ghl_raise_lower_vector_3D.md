# ghl_raise_lower_vector_3D

```c
#define ghl_raise_lower_vector_3D(gamma, vec, vec_inv) \
  vec_inv[0] = gamma[0][0] * vec[0]  \
             + gamma[0][1] * vec[1]  \
             + gamma[0][2] * vec[2]; \
                                     \
  vec_inv[1] = gamma[0][1] * vec[0]  \
             + gamma[1][1] * vec[1]  \
             + gamma[1][2] * vec[2]; \
                                     \
  vec_inv[2] = gamma[0][2] * vec[0]  \
             + gamma[1][2] * vec[1]  \
             + gamma[2][2] * vec[2];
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

The `ghl_raise_lower_vector_3D` function macro computes the inverse of a given 3-vector `vec`. This works for either raising or lowering, as the input metric determines which is taking place. The macro should either be given

$v^\alpha$ and $\gamma\_{\alpha \beta}$ to compute $v\_\beta$

or

$v\_\alpha$ and $\gamma^{\alpha \beta}$ to compute $v^\beta$.