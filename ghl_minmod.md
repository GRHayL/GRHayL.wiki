# ghl_minmod

```c
double ghl_minmod(
      const double a,
      const double b)
```

## Input Arguments:
- U_m2
  - Type: double
  - Description: value of variable at index $i-2$
- U_m1
  - Type: double
  - Description: value of variable at index $i-1$

## Returns `double`
- returns the approximate $\Delta U$ value for use in `minmod`, `mc`, and `superbee` reconstruction methods

# Function Description

The `ghl_minmod` function computes the value of $\Delta U$ to use in e.g. the `ghl_minmod_reconstruction` function and uses the logic
```
         { a if |a| < |b| and ab > 0
result = { b if |b| < |a| and ab > 0
         { 0 if ab <= 0
```
to determine what should be used to approximate $\Delta U$.