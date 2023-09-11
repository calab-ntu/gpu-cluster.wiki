Tutorials of conducting various tasks on Eureka. 
* [Running GAMER](#running-gamer)
* [Running FLASH](#running-flash)


## Running GAMER

### For experienced users

* `Makefile`:
   * Set `GPU_ARCH=TURING` on eureka or `GPU_ARCH=AMPERE` on spock
   * Use the Intel compiler 
   * Library paths are predefined under `NTU-eureka`
   * Alternatively, you can specify both the compiler and library paths using the machine configuration file `eureka_intel.config` on eureka or `spock_intel.config` on spock (see this [wiki](https://github.com/gamer-project/gamer/wiki/Installation%3A-Configure.py) page for details)
* Set `OMP_NTHREAD  8` on both eureka and spock in `Input__Parameter`
* Example job scripts can be found at `gamer/example/queue/submit_eureka.job` and `gamer/example/queue/submit_spock.job`. To request a different number of nodes, one can simply modify `nodes=2` but keep everything else the same.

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
cp ../example/test_problem/Hydro/BlastWave/generate_make.sh .
```

Edit `generate_make.sh`.
* eureka
```
PYTHON=python3
${PYTHON} configure.py --machine=eureka_intel --model=HYDRO --hdf5=true --mpi=true --gpu=true --gpu_arch=TURING
```
* spock
```
PYTHON=python3
${PYTHON} configure.py --machine=spock_intel --model=HYDRO --hdf5=true --mpi=true --gpu=true --gpu_arch=AMPERE
```

Generate the executable `gamer`.
```
sh generate_make.sh
make clean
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
On eureka, we recommend to launch 2 MPI processes per node and 8
OpenMP threads per MPI process (which is also the default configuration
in `submit_eureka.job` &#8594; `mpirun -map-by ppr:2:socket:pe=8`).
On spock, we recommend to launch 4 MPI processes per node and 8
OpenMP threads per MPI process (which is also the default configuration
in `submit_spock.job` &#8594; `mpirun -map-by ppr:4:socket:pe=8`).

```
OMP_NTHREAD       8      # number of OpenMP threads (<=0=auto -> omp_get_max_threads) [-1]
```

6\. Run GAMER.

* eureka
``` bash
cp ../../example/queue/submit_eureka.job .
# Edit `submit_eureka.job` to
#  (1) put your email after `#PBS -M` and
#  (2) [optional] replace `nodes=2` by the number of nodes you want to use
qsub submit_eureka.job # It will return a unique job ID (e.g., 4305.eureka00.gpucluster.calab)
```

* spock
``` bash
cp ../../example/queue/submit_spock.job .
# Edit `submit_spock.job` to
#  (1) put your email after `#PBS -M` and
#  (2) [optional] replace `nodes=2` by the number of nodes you want to use
qsub submit_spock.job # It will return a unique job ID (e.g., 4305.spock00.gpucluster.calab)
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
cd plot_script
python3 plot_slice_gas.py -s 10 -e 10

...

display Data_000010_Slice_z_density.png # replace `display` with `feh` on spock
```

[[images/blastwave.png | alt=blastwave]]


## Running FLASH
TBF


<br>

## Links
[[ Home | Home ]]
