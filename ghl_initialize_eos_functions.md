
# ghl_initialize_eos_functions

```c
void ghl_initialize_eos_functions(
      ghl_eos_t const eos_type)
```

## Input Arguments:
- eos_type
  - Type: ghl_eos_t
  - Description: enum designating the type of EOS being initialized

## Returns `void`

# Function Description

The `ghl_initialize_eos_functions` function initializes the EOS function pointers to the NRPyEOS implementation provided by GRHayL. It handles all provided EOS with the argument steering how the pointers are initialized. Additionally, `ghl_con2prim_multi_method` is initialized to point to either `ghl_con2prim_hybrid_multi_method` or `ghl_con2prim_tabulated_multi_method` depending on the chosen EOS.