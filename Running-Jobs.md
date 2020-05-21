## Run GAMER
   1. Edit `Makefile` to set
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