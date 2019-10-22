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
* `-q:v 1`
* `-vframes <NUMBER>`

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
* `-b:a <AUDIO_BITRATE>`
* `-b:v <VIDEO_BITRATE>`
* `-t <TIME_SECOND>`
* `-vf reverse -af areverse`

## video concatenation
```shell
ffmpeg -f concat -safe 0 -i list.txt -c copy out.mp4
```

#### global options
#### input options
* `-i list.txt`
```txt
# Absolute path or Relative path from CD(not from list.txt file.).
file '/path/to/video1.mp4'
file '/path/to/video2.mp4'
file '/path/to/video3.mp4'
```
#### output options
