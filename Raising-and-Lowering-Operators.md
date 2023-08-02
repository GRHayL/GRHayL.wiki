# Metric Helpers

Since there are many cases where vectors need to be raised, lowered, or squared, GRHayL provides basic functions to compute these via C preprocessor macros. These macros can be passed the `gammaDD` or `gammaUU` elements from `ghl_metric_quantities` for 3D vectors, and `g4DD` or `g4UU` from `ADM_metric_aux` for 4D vectors. They can also be used with any other array with the same memory scheme, as they are not tied to the actual struct.

3D:

* [ghl_raise_lower_vector_3D](https://github.com/GRHayL/GRHayL/wiki/ghl_raise_lower_vector_3D)
* [ghl_compute_vec2_from_vec3D](https://github.com/GRHayL/GRHayL/wiki/ghl_compute_vec2_from_vec3D)

4D:

* [ghl_raise_lower_vector_4D](https://github.com/GRHayL/GRHayL/wiki/ghl_raise_lower_vector_4D)
* [ghl_compute_vec2_from_vec4D](https://github.com/GRHayL/GRHayL/wiki/ghl_compute_vec2_from_vec4D)
