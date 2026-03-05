# Software List
* [Eureka](#Eureka)
* [Spock](#Spock)
* [Module Usage](#module-usage)

## Eureka

Software is installed in `/software`. Default versions are marked by &#x1F4CC;.

|Software|Version|
|:---------|:---------|
|  cuda    | 10.1 <br> 10.0 <br> 10.2 <br> 11.3 &#x1F4CC; <br> 11.4 |
|  fftw    | 2.1.5-intel-2022.0.1-oneapi &#x1F4CC; <br> 2.1.5-intel-2023.0.0-oneapi <br> 2.1.5-gnu <br> 3.3.10-intel-2022.0.1-onepai &#x1F4CC; <br> 3.3.10-gnu-9.3.0 |
|  gcc     | 8.4.0  <br> 9.3.0 &#x1F4CC; |
| gnuplot  | 5.2.8 &#x1F4CC; |
|  gsl     | 2.6 &#x1F4CC; |
|  hdf5    | 1.8.13 <br> 1.10.6 &#x1F4CC; |
| intel    | oneAPI-2021 <br> oneAPI-2022 &#x1F4CC; <br> oneAPI-2023 |
| openmpi  | 4.1.1-intel-2022.0.1-oneapi &#x1F4CC; <br> 4.1.1-intel-2023.0.0 <br> 4.1.1-gnu-9.3.0 |
| valgrind | 3.15.0 &#x1F4CC; |


## Spock

Software is installed in `/software`. Default versions are marked by &#x1F4CC;.
* Default package modules will be automatically loaded while login `Spock`.

|Software|Version|
|:---------|:---------|
|  cuda    | 12.1 <br> 13.0 &#x1F4CC; |
|  fftw    | 2.1.5-intel-2023.1.0-openmpi-4.1.5-ucx_mt <br> 2.1.5-gnu-11.4.0-openmpi-4.1.5-ucx_mt <br> 3.3.10-intel-2023.1.0-openmpi-4.1.5-ucx_mt &#x1F4CC; <br> 3.3.10-gnu-11.4.0-openmpi-4.1.5-ucx_mt <br> 3.3.10-hpcx-2.15-gcc-cuda12-mt-ompi |
|  gcc     | 11.4.0 &#x1F4CC; |
|  gsl     | 2.6-intel-2023.1.0 &#x1F4CC; <br> 2.6-gnu-11.4.0 |
|  hdf5    | 1.10.6-intel-2023.1.0 &#x1F4CC; <br> 1.10.6-gnu-11.4.0 <br> 1.10.6-hpcx-2.15-gcc-cuda12-mt-ompi |
| intel    | oneAPI-2023.1.0 &#x1F4CC; |
| openmpi  | 4.1.5-ucx_mt-intel-2023.1.0 &#x1F4CC; <br> 4.1.1-ucx_mt-gnu-11.3.0 |
| hpcx     | 2.15-gcc-cuda12-mt-ompi |
| valgrind | 3.15.0 &#x1F4CC; |


## Module Usage
* Show available modules
  ```
  module avail
  ```
* Load module
  ```
  module load [module name]
  ```
  > Notice that modules under the same category are conflict. e.g. cuda/10.2 and cuda/11.3
* Switch modules in the same category
  ```
  module switch [module 1] [module 2]
  ```
* Load your own modulefile
  ```
  module add [module file]
  ```
* Unload module
  ```
  module unload [module name]
  ```
* Show loaded modules
  ```
  module list
  ```
* Unload all modules
  ```
  module purge
  ```
Ref. [Environment Modules ](http://modules.sourceforge.net/)


## Using Default and Non-Default Software (Eureka only)

Nothing needs to be done when using default software. To switch to non-default
software, one will need to set the environment variables `PATH` and `LD_LIBRARY_PATH`
in `~/.bashrc`. See below for an example of switching to `cuda 10.0`.

```bash
# Edit ~/.bashrc to add the following lines
CUDA_PATH=/software/cuda/10.0
export PATH=$CUDA_PATH/bin:$PATH
export LD_LIBRARY_PATH=$CUDA_PATH/lib64:$LD_LIBRARY_PATH
```

<br>

## Links
[[ Home | Home ]]