This page contains some tips when using Eureka. 
* [Making movies](#making-movies)
* [Changing password](#changing-password)
* [Using GNU Screen](#screen)


### Making movies

```bash
ffmpeg -framerate 10/1 -i YOUR_FIGURES_%06d.png -c:v libx264 -preset slow -tune animation \
       -pix_fmt yuv420p -s 1920x1200 YOUR_MOVIE.mp4
```
Replace `YOUR_FIGURES_%06d.png` and `YOUR_MOVIE.mp4` by your filenames. Adjust `-framerate 10/1` and `-s 1920x1200`, if necessary.


### Changing password
```bash
yppasswd
```
> Changing NIS account information for xxxxxx on tumaz. <br>
> Please enter old password: <br>
> Changing NIS password for testuser on tumaz. <br>
> Please enter new password: <br>
> Please retype new password: <br>
> <br>
> The NIS password has been changed on tumaz.


### Changing password


## Links
* [[ Home Page | Home ]]
