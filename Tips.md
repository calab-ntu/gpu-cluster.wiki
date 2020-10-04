This page contains some tips when using Eureka. 
* [Making movies](#making-movies)
* [Changing password](#changing-password)
* [GNU Screen](#gnu-screen)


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


### GNU Screen

[GNU Screen](https://en.wikipedia.org/wiki/GNU_Screen) is a
terminal multiplexer for the following tasks.
* Managing multiple windows/programs with a single command-line interface.
* Detaching a screen session and reattaching it later.

Programs running in `Screen` will NOT be terminated even when a user is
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


<br>

## Links
* [[ Home Page | Home ]]
