# [FFmpeg](https://www.ffmpeg.org/)

## video to image
`$ ffmpeg -i video.mp4 -r 30 image_%04d.jpg`

#### global options
#### input options
#### output options
* `-vcodec png | mjpeg`
* `-vf scale=3840:-1 -sws_flags bicubic`

## image to video
`$ ffmpeg -r 30 -i image_%04d.jpg -r 30 video.mp4`

#### global options
#### input options
* `-start_number <NUMBER>`
#### output options
* `-vcodec libx264`
* `-pix_fmt yuv420p`

## YUV to JPEG
`$ ffmpeg -video_size <WIDTH>x<HEIGHT> -pixel_format nv12 -i image_nv12.yuv image_nv12.jpg`

#### global options
#### input options
#### output options
