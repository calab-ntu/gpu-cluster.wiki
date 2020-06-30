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
> ppr:n -> On each node, launch n processes. <br>
> pe=1  -> Bind each process to 1 CPUs.

### Commands
* Submit job: `qsub YOUR_JOB_SCRIPT`  You will get a unique `JOB_ID` for this job (e.g., 7235) <br>
  See [[ qsub doc | http://docs.adaptivecomputing.com/torque/4-0-2/Content/topics/commands/qsub.htm ]] for option details.
* Query job: `qstat or qstat -n` (also try `showq`)
* Delete job: `qdel JOB_ID`
* Interactive queue: `qsub -I -lnodes=1:ppn=16 -lwalltime=4:0:0`
  > lnodes=1  -> use 1 node <br>
  > ppn=16    -> use 16 threads on each node <br>
  > lwalltime -> time limit of the job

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