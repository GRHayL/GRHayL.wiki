## EOS initialization functions
Recommended initialization functions:
* [[ghl_initialize_simple_eos_functions_and_params]]
* [[ghl_initialize_hybrid_eos_functions_and_params]]
* [[ghl_initialize_tabulated_eos_functions_and_params]]

Lower-level EOS initialization functions (not recommended for most users):
* [[ghl_initialize_eos_functions]]
* [[ghl_initialize_simple_eos]]
* [[ghl_initialize_hybrid_eos]]
* [[ghl_initialize_tabulated_eos]]

### EOS-specific functions
These functions are all defined as pointers. They are set to point to the provided NRPyEOS functions by the EOS initialization functions. By redirecting the function pointer to the new function, individual EOS functions can be swapped out with alternative versions.


### General-use function pointer
* [[ghl_compute_h_and_cs2]]

### Hybrid EOS
* [[ghl_hybrid_compute_P_cold]]
* [[ghl_hybrid_compute_P_cold_and_eps_cold]]
* [[ghl_hybrid_compute_epsilon]]
* [[ghl_hybrid_compute_entropy_function]]
* [[ghl_hybrid_find_polytropic_index]]
* [[ghl_hybrid_get_K_and_Gamma]]
* [[ghl_hybrid_set_K_ppoly_and_eps_integ_consts]]

### Tabulated EOS
* [[ghl_tabulated_compute_P_eps_from_T]]
* [[ghl_tabulated_compute_P_eps_S_from_T]]
* [[ghl_tabulated_enforce_bounds_rho_Ye_T]]