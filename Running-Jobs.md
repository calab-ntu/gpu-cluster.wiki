## Queuing system
### Command
* Job submitting examples: `/work1/shared/submit_hulk_openmpi-*`
* Submit job: `qsub YOUR_JOB_SCRIPT`  You will get a unique `JOB_ID` for this job (e.g., 7235)
* Query job: `qstat or qstat -n` (also try `showq`)
* Delete job: `qdel JOB_ID`
* Interactive queue: `qsub -I -lnodes=1:ppn=6 -lwalltime=4:0:0`

### Map for queuing system
|  node  | type of q |
|:-------|:----------|
|eureka01|   tsetq   |
|eureka02|   testq   |
|eureka03|   workq   |
|eureka04|   workq   |
|eureka05|   testq   |
|eureka06|   workq   |
|eureka07|   testq   |
|eureka08|   testq   |
|eureka09|   testq   |
|eureka10|   workq   |
|eureka11|   testq   |
|eureka12|   workq   |
|eureka13|   testq   |
|eureka14|   testq   |
|eureka15|   workq   |
|eureka16|   workq   |
|eureka17|   testq   |
|eureka18|   testq   |
|eureka19|   testq   |
|eureka20|   testq   |
|eureka21|   testq   |
|eureka22|   workq   |
|eureka23|   workq   |
|eureka24|   testq   |
|eureka25|   testq   |
|eureka26|   workq   |
|eureka27|   testq   |
|eureka28|   workq   |
|eureka29|   workq   |
|eureka30|   workq   |
|eureka31|   workq   |
|eureka32|   titanxq |
|eureka33|   gtx1080tiq   |

## Run GAMER
Edit `Makefile` to set
```
GPU=TURING
CUDA_PATH := /software/cuda/default
FFTW_PATH := /software/fftw/default
MPI_PATH  := /software/openmpi/default
HDF5_PATH := /software/hdf5/default
GSL_PATH  := /software/gsl/default
```
If you encounter the error message `ERROR : CUDA ERROR : out of memory !!`, try reducing `GPU_NSTREAM` in `Input__Parameter` to 16 (or even smaller like 8 if the issue persists) <br>
Example job script: <br>
https://github.com/gamer-project/gamer/blob/master/example/queue/submit_eureka.job

## Link
[[ Home | Home ]]