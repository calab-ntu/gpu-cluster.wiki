## Login Node

* Maximum number of CPUs: 4
* Maximum CPU memory: 32 GB
* Maximum wall time: 1 min

Users violating the above policies will receive a warning email and
the corresponding jobs will be terminated without further notice.


## Computing Node

* Do not waste resources.
* Do not `ssh` to computing nodes unless they have been assigned to you
by the queuing system. Consider using the interactive queue
(see [[Running Jobs|Running Jobs]]).
* Always request the entire node (i.e., with `ppn=16` in your job script) even
for non-parallel jobs to avoid potential job conflicts. 


## Storage:

* Avoid storing simulation data under `/home` (which has a 1 GB quota)
&#8594; use `/work1` or `/project*`.


<br>

## Links
[[ Home | Home ]]
