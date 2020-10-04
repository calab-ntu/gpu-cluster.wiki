## Queuing System

### Commands
* Submit a batch job: `qsub YOUR_JOB_SCRIPT`  You will get a unique `JOB_ID` for this job (e.g., 7235). <br>
  See [[ qsub doc | http://docs.adaptivecomputing.com/torque/4-0-2/Content/topics/commands/qsub.htm ]] for option details.


* Query job: `qstat`, `qstat -n`, `showq`
* Delete job: `qdel JOB_ID`
* Interactive queue: `qsub -I -lnodes=1:ppn=16 -lwalltime=4:0:0`


### Job Script Example:
```bash
#!/bin/bash

#PBS -N YOUR_JOB_NAME
#PBS -M YOUR_EMAIL
#PBS -m abe
#PBS -q workq
#PBS -k n
#PBS -l walltime=4:00:00
#PBS -l nodes=1:ppn=16

mpirun -map-by ppr:16:socket:pe=1 ./YOUR_EXECUTABLE 1>>stdou 2>>stderr
```
> `PBS -N` &#8594; Name of your job <br>
> `PBS -M` &#8594; Your email address <br>
> `PBS -m` &#8594; Specifying email notification <br>
> `PBS -q` &#8594; Specifying queue (see [Supported Queues](#supported-queues)) <br>
> `PBS -k` &#8594; Retaining output and error files on execution host <br>
> `PBS -l walltime` &#8594; Total wall time <br>
> `PBS -l nodes=X:ppn=Y` &#8594; Number and/or type of nodes (`nodes=X`) and the number of processors per node (`ppn=Y`) <br>
<br>**Caution: always use -ppn=16 to avoid job conflict** <br><br>
> `ppr:n` &#8594; Launch n MPI processes on each node <br>
> `pe=m`  &#8594; Bind m threads per MPI process



### Supported Queues

Use `#PBS -q queue_name` to specify a queue.

| Queue Name   | Property |
|:-------------|:----------|
| workq        | Daily usage (default queue) |
| stableq      | Simulations requiring high stability |
| titanxq      | A single node with two GTX TITAN X GPUs |
| gtx1080tiq   | A single node with two GTX 1080 Ti GPUs |
| maintenanceq | Maintenance only |

## GAMER

See the tutorial of [[ Running GAMER | Tutorials#running-gamer ]].


## Link
[[ Home | Home ]]