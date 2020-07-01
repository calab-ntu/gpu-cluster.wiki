## Queuing System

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
> `PBS -N` -> Give a name to your job on PBS system. <br>
> `PBS -M` -> Setting email recipient list. <br>
> `PBS -m` -> Specifying email notification. <br>
> `PBS -q` -> Specifying queue and/or server. <br>
> `PBS -k` -> Retaining output and error files on execution host <br>
> `PBS -l walltime` -> Request total wall time <br>
> `PBS -l nodes`    -> Request number and/or type of nodes to be reserved for exclusive use by the job. <br>
> `ppr:n` -> On each node, launch n processes. **Always use -ppn=16 to avoid job conflict.** <br>
> `pe=1`  -> Bind each process to 1 CPU.

### Commands
* Submit job: `qsub YOUR_JOB_SCRIPT`  You will get a unique `JOB_ID` for this job (e.g., 7235) <br>
  See [[ qsub doc | http://docs.adaptivecomputing.com/torque/4-0-2/Content/topics/commands/qsub.htm ]] for option details.
* Query job: `qstat or qstat -n` (also try `showq`)
* Delete job: `qdel JOB_ID`
* Interactive queue: `qsub -I -lnodes=1:ppn=16 -lwalltime=4:0:0`
  > `lnodes=1`  -> use 1 node <br>
  > `ppn=16`    -> use 16 CPU cores on each node (always do that) <br>
  > `lwalltime` -> time limit of the job

### Supported queues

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