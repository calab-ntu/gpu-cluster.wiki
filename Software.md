## Software list

Software is installed in `/software`. Default versions are marked by &#x1F4CC;.
|Software|Version|
|:---------|:---------|
|  cuda    | 10.1 <br> 10.0 <br> 10.2 &#x1F4CC; |
|  fftw    | 2.1.5-intel &#x1F4CC; |
|  gcc     | 8.4.0  <br> 9.3.0 &#x1F4CC; |
| gnuplot  | 5.2.8 &#x1F4CC; |
|  gsl     | 2.6 &#x1F4CC; |
|  hdf5    | 1.8.13 <br> 1.10.6 &#x1F4CC; |
| intel    | 2020 &#x1F4CC; |
| openmpi  | 3.1.5-intel &#x1F4CC; <br> 4.0.3-gnu-mlnx |
| valgrind | 3.15.0 &#x1F4CC; |


## How to use non-default software

Nothing needs to be done for using default software. However, for non-default software,
you will need to set the environment variables `PATH` and `LD_LIBRARY_PATH`
in `~/.bashrc`. For example, see below for switching to cuda 10.0:

```bash
# Edit ~/.bashrc to add the following lines
CUDA_PATH=/software/cuda/10.0
export PATH=$CUDA_PATH/bin:$PATH
export LD_LIBRARY_PATH=$CUDA_PATH/lib64:$LD_LIBRARY_PATH
```



## Link
[[ Home | Home ]]