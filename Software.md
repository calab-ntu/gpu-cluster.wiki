These softwares are under directory `/software`.
If you want to use specific version, you can set `PATH` in `~/.bashrc`. Add lines below at the end of `~/.bashrc`
```bash
# User specific aliases and functions
LD_LIBRARY_PATH=/software/hdf5/[version]/lib:$LD_LIBRARY_PATH
LD_LIBRARY_PATH=/software/openmpi/[version]/lib:$LD_LIBRARY_PATH
LD_LIBRARY_PATH=/software/gsl/[version]/lib:$LD_LIBRARY_PATH
LD_LIBRARY_PATH=/software/cuda/[version]/lib64:$LD_LIBRARY_PATH

PATH=/software/hdf5/[version]/bin:$PATH
PATH=/software/gnuplot/[version]/bin:$PATH
PATH=/software/cuda/[version]/bin:$PATH
PATH=/software/openmpi/[version]/bin:$PATH

export LD_LIBRARY_PATH
export PATH
```

## Necessary software for GAMER
|software|version|
|:-------|:------|
|  gcc   | * 9.3.0 (default) <br> * 8.4.0 |
|  cuda  | * 10.2 (default) <br> * 10.1 <br> * 10.0 |
|  fftw  | * 2.1.5-intel (default) |
| openmpi| * 3.1.5-intel (default) <br> * 4.0.3-gnu-mlnx |
|  hdf5  | * 1.10.6 (default) <br> * 1.8.13 |
|  gsl   | * 2.6 (default) |

## Useful softwares
|software|version|
|-------:|------:|
|gnuplot | * 5.2.8 (default) |


## Link
[[ Home | Home ]]