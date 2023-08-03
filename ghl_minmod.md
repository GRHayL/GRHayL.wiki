# ghl_minmod

```c
double ghl_minmod(
      const double a,
      const double b)
```

## Input Arguments:
- a
  - Type: double
  - Description: first approximation of $\Delta U$
- b
  - Type: double
  - Description: second approximation of $\Delta U$

## Returns `double`
- returns the approximate $\Delta U$ value for use in [ghl_minmod_reconstruction](ghl_minmod_reconstruction), [ghl_mc_reconstruction](ghl_mc_reconstruction), and [ghl_superbee_reconstruction](ghl_superbee_reconstruction) reconstruction methods

# Function Description

The `ghl_minmod` function computes the value of $\Delta U$ to use in e.g. the `ghl_minmod_reconstruction` function and uses the logic
```
         { a if |a| < |b| and ab > 0
result = { b if |b| < |a| and ab > 0
         { 0 if ab <= 0
```
to determine what should be used to approximate $\Delta U$.