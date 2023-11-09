## Flux_source functions
* [[ghl_compute_enthalpy_and_cs2]]
* [ghl_calculate_characteristic_speed_dirn0](ghl_calculate_characteristic_speed)
* [ghl_calculate_characteristic_speed_dirn1](ghl_calculate_characteristic_speed)
* [ghl_calculate_characteristic_speed_dirn2](ghl_calculate_characteristic_speed)
* [ghl_calculate_HLLE_fluxes_dirn0](ghl_calculate_HLLE_fluxes)
* [ghl_calculate_HLLE_fluxes_dirn1](ghl_calculate_HLLE_fluxes)
* [ghl_calculate_HLLE_fluxes_dirn2](ghl_calculate_HLLE_fluxes)
* [[ghl_calculate_source_terms]]

## EOS-specific functions

Note that the above flux function pointers alias these functions, so these are rarely called directly.

### Hybrid EOS
* [ghl_calculate_HLLE_fluxes_dirn0_hybrid](ghl_calculate_HLLE_fluxes)
* [ghl_calculate_HLLE_fluxes_dirn1_hybrid](ghl_calculate_HLLE_fluxes)
* [ghl_calculate_HLLE_fluxes_dirn2_hybrid](ghl_calculate_HLLE_fluxes)

### Hybrid EOS + entropy evolution
* [ghl_calculate_HLLE_fluxes_dirn0_hybrid_entropy](ghl_calculate_HLLE_fluxes)
* [ghl_calculate_HLLE_fluxes_dirn1_hybrid_entropy](ghl_calculate_HLLE_fluxes)
* [ghl_calculate_HLLE_fluxes_dirn2_hybrid_entropy](ghl_calculate_HLLE_fluxes)

### Tabulated EOS
* [ghl_calculate_HLLE_fluxes_dirn0_tabulated](ghl_calculate_HLLE_fluxes)
* [ghl_calculate_HLLE_fluxes_dirn1_tabulated](ghl_calculate_HLLE_fluxes)
* [ghl_calculate_HLLE_fluxes_dirn2_tabulated](ghl_calculate_HLLE_fluxes)

### Tabulated EOS + entropy evolution
* [ghl_calculate_HLLE_fluxes_dirn0_tabulated_entropy](ghl_calculate_HLLE_fluxes)
* [ghl_calculate_HLLE_fluxes_dirn1_tabulated_entropy](ghl_calculate_HLLE_fluxes)
* [ghl_calculate_HLLE_fluxes_dirn2_tabulated_entropy](ghl_calculate_HLLE_fluxes)