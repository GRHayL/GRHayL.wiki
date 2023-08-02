# ghl_raise_lower_vector_4D

```c
#define ghl_raise_lower_vector_4D(g4, vec, vec_inv)   \
  vec_inv[0] = g4[0][0] * vec[0] + g4[0][1] * vec[1]  \
             + g4[0][2] * vec[2] + g4[0][3] * vec[3]; \
                                                      \
  vec_inv[1] = g4[0][1] * vec[0] + g4[1][1] * vec[1]  \
             + g4[1][2] * vec[2] + g4[1][3] * vec[3]; \
                                                      \
  vec_inv[2] = g4[0][2] * vec[0] + g4[1][2] * vec[1]  \
             + g4[2][2] * vec[2] + g4[2][3] * vec[3]; \
                                                      \
  vec_inv[3] = g4[0][3] * vec[0] + g4[1][3] * vec[1]  \
             + g4[2][3] * vec[2] + g4[3][3] * vec[3];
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

The `ghl_raise_lower_vector_4D` function macro computes the inverse of a given 4-vector `vec`. This works for either raising or lowering, as the input metric determines which is taking place. The macro should either be given $v^\alpha$ and $\g\_{\alpha \beta}$ to compute $v\_\beta$, or $v\_\alpha$ and $\g^{\alpha \beta}$ to compute $v^\beta$.