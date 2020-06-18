## Queuing system
### Command
* Job submitting examples: `/work1/shared/submit_hulk_openmpi-*`
* Submit job: `qsub YOUR_JOB_SCRIPT`  You will get a unique `JOB_ID` for this job (e.g., 7235) <br>
  See [[ qsub doc | http://docs.adaptivecomputing.com/torque/4-0-2/Content/topics/commands/qsub.htm ]] for option details.
* Query job: `qstat or qstat -n` (also try `showq`)
* Delete job: `qdel JOB_ID`
* Interactive queue: `qsub -I -lnodes=1:ppn=16 -lwalltime=4:0:0`

### Node types for queuing system
| type of q |  describe |
|:----------|:----------|
|   wrokq   | Stable and ready to work |
|   testq   | Is been maintained |
|   titanxq | Computing node with 2 GTX titanx GPU |
|   1080tiq | Computing node with GTX 1080ti GPU |

## GAMER

See the tutorial of [[ Running GAMER | Tutorials#running-gamer ]].


## Link
[[ Home | Home ]]