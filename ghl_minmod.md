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
- returns the approximate $\Delta U$ value

# Function Description

The `ghl_minmod` function computes the value of $\Delta U$  for use in [[ghl_minmod_reconstruction]], [[ghl_mc_reconstruction]], and [[ghl_superbee_reconstruction]] reconstruction methods and uses the logic
```
         { a if |a| < |b| and ab > 0
result = { b if |b| < |a| and ab > 0
         { 0 if ab <= 0
```
to determine what should be used to approximate $\Delta U$.