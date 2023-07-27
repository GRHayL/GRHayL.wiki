# ghl_extrinsic_curvature

```c
typedef struct ghl_extrinsic_curvature {
  double K[3][3];
} ghl_extrinsic_curvature;
```

## Elements
- K[3][3]
  - Type: double array
  - Description: the extrinsic curvature ${K_i j}$

## Notes
This struct is used to store the extrinsic curvature $K_{i j}$. All elements of the array can be initialized by using the [ghl_initialize_extrinsic_curvature](https://github.com/GRHayL/GRHayL/wiki/ghl_initialize_extrinsic_curvature) function.
