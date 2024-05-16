# ghl_con2prim_method_t

```c
typedef enum {
  None = -1,
  Noble2D,
  Noble1D,
  Noble1D_entropy,
  Noble1D_entropy2,
  Font1D,
  CerdaDuran2D,
  CerdaDuran3D,
  Palenzuela1D,
  Palenzuela1D_entropy,
  Newman1D,
  Newman1D_entropy
} ghl_con2prim_method_t;
```

# Description

This enum lists all Con2Prim routines. This allows for e.g. the Noble2D Con2Prim routine to be referred to via the `Noble2D` enum variable. This is primarily used in the selection routines