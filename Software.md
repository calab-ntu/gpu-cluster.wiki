These softwares are under directory `/software`.
You can set `PATH` in `~/.bashrc`. Add lines below at the end of `~/.bashrc`
```bash
# User specific aliases and functions
LD_LIBRARY_PATH=/software/hdf5/default/lib:$LD_LIBRARY_PATH
LD_LIBRARY_PATH=/software/openmpi/default/lib:$LD_LIBRARY_PATH
LD_LIBRARY_PATH=/software/gsl/default/lib:$LD_LIBRARY_PATH
LD_LIBRARY_PATH=/software/cuda/default/lib64:$LD_LIBRARY_PATH

PATH=/software/hdf5/default/bin:$PATH
PATH=/software/gnuplot/default/bin:$PATH
PATH=/software/cuda/default/bin:$PATH
PATH=/software/openmpi/default/bin:$PATH

export LD_LIBRARY_PATH
export PATH
```

## Necessary software for GAMER
* gcc
   * 9.3.0 (default)
   * 8.4.0
* cuda
   * 10.2 (default)
   * 10.1
   * 10.0
* fftw
   * 2.1.5-intel (default)
* openmpi
   * 3.1.5-intel (default)
   * 4.0.3-gnu-mlnx
* hdf5
   * 1.10.6 (default)
   * 1.8.13
* gsl
   * 2.6 (default)

## Useful softwares
* gnuplot
   * 5.2.8 (default)


## Link
[[ Home | Home ]]