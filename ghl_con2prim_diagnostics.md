typedef struct ghl_con2prim_diagnostics {
  bool c2p_failed;
  int failures;
  int failure_checker;
  int speed_limited;
  int which_routine;
  int backup[3];
  int nan_found;
  int c2p_fail_flag;
  double error_int_numer;
  double error_int_denom;
  int n_iter;
} ghl_con2prim_diagnostics;
