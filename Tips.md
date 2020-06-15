### Making movies

```bash
ffmpeg -framerate 10/1 -i YOUR_FIGURES_%06d.png -c:v libx264 -preset slow -tune animation \
       -pix_fmt yuv420p -s 1920x1200 YOUR_MOVIE.mp4
```
Replace `YOUR_FIGURES_%06d.png` and `YOUR_MOVIE.mp4` by your filenames. Adjust `-framerate 10/1` and `-s 1920x1200`, if necessary.

### Change password
```bash
yppasswd
```

<br>

## Links
* [[ Home Page | Home ]]
