## Queuing system
### Command
* Job submitting examples: `/work1/shared/submit_hulk_openmpi-*`
* Submit job: `qsub YOUR_JOB_SCRIPT`  You will get a unique `JOB_ID` for this job (e.g., 7235)
* Query job: `qstat or qstat -n` (also try `showq`)
* Delete job: `qdel JOB_ID`
* Interactive queue: `qsub -I -lnodes=1:ppn=6 -lwalltime=4:0:0`

### Usage for queuing system
|  node  | usage of q |
|:-------|:----------|
|eureka01-31|   gamerq   |
|eureka32|   titanxq  |
|eureka33|   deep learning   |

## GAMER

See the tutorial of [[ Running GAMER | Tutorials#running-gamer ]].


## Link
[[ Home | Home ]]