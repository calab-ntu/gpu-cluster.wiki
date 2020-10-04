## Login Node
1. Maximum number of CPUs: 4
2. Maximum CPU memory: 32G
3. Maximum walltime: 1 min

Users violating the above policies will receive a warning email and
the corresponding jobs will be terminated without further notice.


## Computing Node
1. Do not waste resources.
2. Do not `ssh` to computing nodes unless they have been assigned to you
by the queuing system. Consider using the interactive queue
(see [[Running Jobs|Running Jobs]]).
3. Always request the entire node (i.e., with `ppn=16` in your job script) even
for non-parallel jobs to avoid potential job conflicts. 


## Storage:
1. Avoid storing simulation data under `/home` (which has a 1 GB quota)
&#8594; use `/work1` or `/project*`.


<br>

## Links
[[ Home | Home ]]
