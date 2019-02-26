# [FFmpeg](https://www.ffmpeg.org/)

## video to image
```shell
ffmpeg -i video.mp4 -r 30 image_%04d.jpg
```

#### global options
#### input options
#### output options
* `-vcodec png | mjpeg`
* `-vf scale=3840:-1 -sws_flags bicubic`

## image to video
```shell
ffmpeg -r 30 -i image_%04d.jpg -r 30 video.mp4
```

#### global options
#### input options
* `-start_number <NUMBER>`
* `-loop 1`
#### output options
* `-vcodec libx264`
* `-pix_fmt yuv420p`
* `-t <TIME_SECOND>`

## YUV to JPEG
```shell
ffmpeg -i image.yuv image.jpg
```

#### global options
#### input options
* `-s <WIDTH>x<HEIGHT>`
* `-pix_fmt nv12`
#### output options

## video to video
```shell
ffmpeg -i video.mp4 out.mp4
```

#### global options
#### input options
* `-ss <TIME_SECOND>`
#### output options
* `-t <TIME_SECOND>`
* `-vf reverse -af areverse`
