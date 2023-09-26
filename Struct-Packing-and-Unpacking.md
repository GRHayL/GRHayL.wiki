# Struct Packing/Unpacking

# Simple Data Transfer Functions
Several structs are frequently packed with grid variable data and unpacked into grid variables, so we provide functions to transfer this data using a function instead of manually setting each element. The following are simple data packing functions:

* [[ghl_initialize_params]]
* [[ghl_initialize_metric]]
* [[ghl_enforce_detgtij_and_initialize_ADM_metric]]
* [[ghl_compute_ADM_auxiliaries]]
* [[ghl_initialize_extrinsic_curvature]]
* [[ghl_initialize_conservatives]]
* [[ghl_initialize_primitives]]
* [[ghl_initialize_stress_energy]]

The following are simple data unpacking functions:
* [[ghl_return_conservatives]]
* [[ghl_return_primitives]]
* [[ghl_return_stress_energy]]

The following are the primary EOS initialization functions:
* [[ghl_initialize_simple_eos_functions_and_params]]
* [[ghl_initialize_hybrid_eos_functions_and_params]]
* [[ghl_initialize_tabulated_eos_functions_and_params]]