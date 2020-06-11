## Running GAMER

### For experienced users

TBF

### For beginners

Here is a basic but complete example for running GAMER on Eureka using the
[3D Blast Wave](https://github.com/gamer-project/gamer/wiki/Quick-Start%3A-3D-Blast-Wave)
test as a demo.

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

Edit the `Makefile` (e.g., `vim Makefile`) as follows.

* Set the simulation options.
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

Compile the code.
``` bash
make -j 8 
```