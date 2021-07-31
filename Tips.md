This page contains some tips when using Eureka. 
* [Making movies](#making-movies)
* [Changing password](#changing-password)
* [GNU screen](#gnu-screen)
* [GPU hangs](#gpu-hangs)
* [Debug for \"No components were able to be opened in the pml framework\" when running MPI](#debug-for-"No-components-were-able-to-be-opened-in-the-pml-framework\"-when-running-mpi-(with-ucx-library))


### Making movies

```bash
ffmpeg -framerate 10/1 -i YOUR_FIGURES_%06d.png -c:v libx264 -preset slow -tune animation \
       -pix_fmt yuv420p -s 1920x1200 YOUR_MOVIE.mp4
```
Replace `YOUR_FIGURES_%06d.png` and `YOUR_MOVIE.mp4` by target filenames. Adjust `-framerate 10/1` and `-s 1920x1200`, if necessary.


### Changing password

```bash
yppasswd

> Changing NIS account information for xxxxxx on tumaz.
> Please enter old password:
> Changing NIS password for testuser on tumaz.
> Please enter new password:
> Please retype new password:

> The NIS password has been changed on tumaz.
```


### GNU screen

[GNU screen](https://en.wikipedia.org/wiki/GNU_Screen) is a
terminal multiplexer for the following tasks.
* Managing multiple windows/programs with a single command-line interface.
* Detaching a screen session and reattaching it later.

Programs running in `screen` will NOT be terminated even when a user is
disconnected. It is thus particularly useful when your network connection
is not very stable (just reattach it).

Common commands for managing screen sessions:
* `screen -S YOUR_SESSION_NAME`: create a new session named `YOUR_SESSION_NAME`
* `screen -DR YOUR_SESSION_NAME`: reattach a session named `YOUR_SESSION_NAME`
* `screen -ls`: list the current running sessions

Common commands within a screen session:
* `Ctrl+a c`: create a new window
* `Ctrl+a "`: list all windows
* `Ctrl+d k`: kill the current window
* `Ctrl+d`: detach the current screen session (which can be reattached later)
* `Ctrl+d Ctrl+\`: terminate the current screen session (which cannot be reattached later)
* `Ctrl+a ?`: help

See https://wiki.archlinux.org/index.php/GNU_Screen for more details.


### GPU hangs
Sometimes a GPU hangs (i.e., stop responding) after terminating a GPU job improperly.
If this happens, follow the steps below to restart the MPS server:
``` bash 
nvidia-smi              # get the PID of nvidia-cuda-mps-server
nvidia-cuda-mps-control # enter the MPS user interface
shutdown_server PID     # kill nvidia-cuda-mps-server
CRTL-C                  # leave the MPS user interface
```

### Debug for "No components were able to be opened in the pml framework" when running MPI (with UCX library)
1. Check Infiniband status by `ibstatus`. For health node, message as below should show up:
```
Infiniband device 'mlx5_0' port 1 status:
default gid:     fe80:0000:0000:0000:1c34:da03:0057:b0a8
base lid:        0x2
sm lid:          0x1
state:           4: ACTIVE
phys state:      5: LinkUp
rate:            100 Gb/sec (4X EDR)
link_layer:      InfiniBand
```
2. If Infiniband status is fine. Try to dump more message by adding
```bash
export OMPI_MCA_pml_ucx_verbose=100
```
in the submit script, or using
```bash
mpirun --mca pml_ucx_verbose 100
```
A quick way for debug test is using `mpirun --mca pml_ucx_verbose 100 -np 1 python -c "from mpi4py import MPI"`, which initiates the `MPI` by python so no need to compile anything.

3. Check the error message. Use Infiniband band failure as example, one will see the following message:
```
[eureka14:126041] pml_ucx.c:198 mca_pml_ucx_open: UCX version 1.12.0
[eureka14:126041] common_ucx.c:304 posix/memory: did not match transport list
[eureka14:126041] common_ucx.c:304 sysv/memory: did not match transport list
[eureka14:126041] common_ucx.c:304 self/memory0: did not match transport list
[eureka14:126041] common_ucx.c:304 tcp/lo: did not match transport list
[eureka14:126041] common_ucx.c:304 tcp/enp4s0: did not match transport list
[eureka14:126041] common_ucx.c:304 cma/memory: did not match transport list
[eureka14:126041] common_ucx.c:304 knem/memory: did not match transport list
[eureka14:126041] common_ucx.c:311 support level is none
```
Compared to health Infiniband connection:
```
[eureka16:10746] pml_ucx.c:198 mca_pml_ucx_open: UCX version 1.12.0
[eureka16:10746] common_ucx.c:304 posix/memory: did not match transport list
[eureka16:10746] common_ucx.c:304 sysv/memory: did not match transport list
[eureka16:10746] common_ucx.c:304 self/memory0: did not match transport list
[eureka16:10746] common_ucx.c:304 tcp/lo: did not match transport list
[eureka16:10746] common_ucx.c:304 tcp/enp4s0: did not match transport list
[eureka16:10746] common_ucx.c:199 driver '../../../../bus/pci/drivers/mlx5_core' matched by 'mlx*'
[eureka16:10746] common_ucx.c:295 rc_verbs/mlx5_0:1: matched both transport and device list
[eureka16:10746] common_ucx.c:311 support level is transports and devices 
```
this indicates IB device `mlx5` is not detected by `common_ucx.c`. One can further check this by using `PATH_TO_UCX/bin/ucx_info -d` to see the device and transport setup. In the mal-functioning case, it will show:
```
# Memory domain: mlx5_0
#     Component: ib
#             register: unlimited, cost: 180 nsec
#           remote key: 8 bytes
#           local memory handle is required for zcopy
#   < no supported devices found >
```

<br>

## Links
* [[ Home Page | Home ]]
