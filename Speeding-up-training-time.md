The training involves calls to LBFGS optimizer. It makes use of some memory to store a limited number of previous iteration results. Increasing this number can lead to a reduced number of training iterations at the cost of increased memory usage. The default value is 5. For modern computers this value can be increased significantly.

In LBFGS.h, line 49:
Change the value 5 to a higher value, say 100.

Make sure ``log_mode=1'' to avoid errors.

Recompile the binary and you are set.

