# Metric Helpers

Since there are many cases where vectors need to be raised, lowered, or squared, GRHayL provides basic functions to compute these. These functions can be passed the `gammaDD` or `gammaUU` elements from `ghl_metric_Quantities` for 3D vectors, and `g4DD` or `g4UU` from `ADM_metric_aux` for 4D vectors.

3D:

* [ghl_raise_vector_3D]
* [ghl_lower_vector_3D]
* [ghl_compute_vec2_from_vecD]
* [ghl_compute_vec2_from_vecU]

4D:

* [ghl_raise_vector_4D]()
* [ghl_lower_vector_4D]()
