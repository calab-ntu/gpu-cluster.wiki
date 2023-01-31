This page contains some tips when using Eureka. 
* [Checking node status](#Checking-node-status)
* [Making movies](#making-movies)
* [Changing password](#changing-password)
* [GNU screen](#gnu-screen)
* [GPU hangs](#gpu-hangs)
* [Debug for "No components were able to be opened in the pml framework" when running MPI](#debug-for-no-components-were-able-to-be-opened-in-the-pml-framework-when-running-mpi-with-ucx-library)

### Checking node status
* `node`   : List node names, properties, and status
* `node f` : List all free nodes
The followings can only work on `eureka00`.
* `node i` : List the idle users.
* `node j` : List the job ID and job user of each node.
* `node t` : List the start time of each job.
* `node a` : List the content with option i, j, and t.
* `node q` : List the "showq" content.
```

### Making movies

```bash
ffmpeg -framerate 10/1 -i YOUR_FIGURES_%06d.png -c:v libx264 -preset slow -tune animation \
       -pix_fmt yuv420p -s 1920x1200 YOUR_MOVIE.mp4
```
Replace `YOUR_FIGURES_%06d.png` and `YOUR_MOVIE.mp4` by target filenames. Adjust `-framerate 10/1` and `-s 1920x1200`, if necessary.

`ffmpeg` [reference](https://blog.miniasp.com/post/2022/10/08/Useful-tool-FFmpeg?fbclid=IwAR2v4Un21QXv2v9AWvvBf0LIVO5nK0bptX5mViRPrRiwoSWjib0hfw9vT64).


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

<br>

## Links
* [[ Home Page | Home ]]
