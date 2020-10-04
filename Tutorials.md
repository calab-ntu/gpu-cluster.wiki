Tutorials of conducting various tasks on Eureka. 
* [Running GAMER](#running-gamer)
* [Running FLASH](#running-flash)


## Running GAMER

### For experienced users

* `Makefile`:
   * Set `GPU_ARCH=TURING`
   * Use the Intel compiler
   * Library paths are predefined under `NTU-eureka`
* Set `OMP_NTHREAD  8` in `Input__Parameter`
* An example job script can be found at `gamer/example/queue/submit_eureka.job`. To request a different number of nodes, one can simply modify `nodes=2` but keep everything else the same.

### For beginners

Here is a basic but complete example based on the
[3D Blast Wave](https://github.com/gamer-project/gamer/wiki/Quick-Start%3A-3D-Blast-Wave)
test. For details, see [GAMER wiki](https://github.com/gamer-project/gamer/wiki).

1\. Go to your `work1` folder.

``` bash
cd /work1/$USER
```

2\. Download GAMER.

``` bash
git clone https://github.com/gamer-project/gamer.git
```

3\. Compile GAMER.

``` bash
cd gamer/src
```

Modify the `Makefile` (e.g., by `vim Makefile`) as follows.

* Set simulation options.
``` makefile
SIMU_OPTION += -DGPU
SIMU_OPTION += -DGPU_ARCH=TURING
#SIMU_OPTION += -DSERIAL
SIMU_OPTION += -DLOAD_BALANCE=HILBERT
SIMU_OPTION += -DSUPPORT_HDF5
```

* Switch to the Intel compiler.
   * Simply uncomment the lines below `intel` and comment out
those below `gnu`.
   * Make sure of switching from `icpc` to `mpicxx` (i.e., the first two lines below).

``` makefile
# intel
# -------------------------------------------------------------------------------
#CXX         = icpc                                      # serial compiler
 CXX         = $(MPI_PATH)/bin/mpicxx                    # MPI compiler
#CXX         = CC                                        # cray wrapper script
 CXXFLAG     = -g -O3                                    # general flags
#CXXFLAG     = -g -O3 -std=c++11 #-gxx-name=YOUR_G++
#CXXFLAG     = -g -fast
 CXXFLAG    += -w1                                       # warning flags
 OPENMPFLAG  = -fopenmp                                  # openmp flag
 LIB         = -limf                                     # libraries and linker flags

# for debug only
ifeq "$(filter -DGAMER_DEBUG, $(SIMU_OPTION))" "-DGAMER_DEBUG"
#CXXFLAG    += -fstack-protector-all
#LIB        += -lssp
endif

# suppress warning when OpenMP is disabled
ifeq "$(filter -DOPENMP, $(SIMU_OPTION))" ""
 CXXFLAG    += -Wno-unknown-pragmas -diag-disable 3180
endif


# gnu
# -------------------------------------------------------------------------------
# CXX         = g++                                       # serial compiler
##CXX         = $(MPI_PATH)/bin/mpicxx                    # MPI compiler
##CXX         = CC                                        # cray wrapper script
# CXXFLAG     = -g -O3                                    # general flags
##CXXFLAG     = -g -O3 -std=c++11
##CXXFLAG     = -g -Ofast
# CXXFLAG    += -Wall -Wextra                             # warning flags
# CXXFLAG    += -Wno-unused-variable -Wno-unused-parameter \
#               -Wno-maybe-uninitialized -Wno-unused-but-set-variable \
#               -Wno-unused-result -Wno-unused-function
# OPENMPFLAG  = -fopenmp                                  # openmp flag
# LIB         =                                           # libraries and linker flags
#
## for debug only
#ifeq "$(filter -DGAMER_DEBUG, $(SIMU_OPTION))" "-DGAMER_DEBUG"
##CXXFLAG    += -fstack-protector-all
#endif
#
## suppress warning when OpenMP is disabled
#ifeq "$(filter -DOPENMP, $(SIMU_OPTION))" ""
# CXXFLAG    += -Wno-unknown-pragmas
#endif
```

* Set library paths (by uncommenting the lines below `NTU-eureka`)
``` makefile
# NTU-eureka (default: openmpi-intel)
CUDA_PATH    := /software/cuda/default
FFTW_PATH    := /software/fftw/default
MPI_PATH     := /software/openmpi/default
HDF5_PATH    := /software/hdf5/default
```

Compile the code.
``` bash
make -j 4
```

4\. Prepare a working folder.
``` bash
cd ../bin/
cp -r ../example/test_problem/Hydro/BlastWave .
cd BlastWave
cp ../gamer .
```

5\. Set `OMP_NTHREAD` in `Input__Parameter`.

This is for setting the number of OpenMP threads per MPI process.
On Eureka, we recommend to launch 2 MPI processes per node and 8
OpenMP threads per MPI process (which is also the default configuration
in `submit_eureka.job` &#8594; `mpirun -map-by ppr:2:socket:pe=8`).

```
OMP_NTHREAD       8      # number of OpenMP threads (<=0=auto -> omp_get_max_threads) [-1]
```

6\. Run GAMER.

``` bash
cp ../../example/queue/submit_eureka.job .
# Edit `submit_eureka.job` to
#  (1) put your email after `#PBS -M` and
#  (2) [optional] replace `nodes=2` by the number of nodes you want to use
qsub submit_eureka.job # It will return a unique job ID (e.g., 4305.eureka00.gpucluster.calab)
```

You can monitor your run by `qstat`:

``` bash
Job id                    Name             User            Time Use S Queue
------------------------- ---------------- --------------- -------- - -----
4305.eureka00              gamer            fish                   0 R workq 
```

The status `R` (the character under `S`) suggests that the task is **Running**.
This small test should take less than 1 min. The status will switch to `C`
once the task is **Complete**.

``` bash
Job id                    Name             User            Time Use S Queue
------------------------- ---------------- --------------- -------- - -----
4305.eureka00              gamer            fish            00:10:20 C workq 
```

7\. Visualize data with `yt`.

``` bash
python plot_slice.py -s 10 -e 10

...

display Data_000010_Slice_z_density.png
```

[[images/blastwave.png | alt=blastwave]]


## Running FLASH
TBF


<br>

## Links
[[ Home | Home ]]
