# Nojoch

Welcome to the Nojoch wiki!

## Install

### Prerequisites

Debian/Ubuntu/Raspbian:

```sh
sudo apt-get install python-gst-1.0 \
    gir1.2-gstreamer-1.0 gir1.2-gst-plugins-base-1.0 \
    gstreamer1.0-plugins-good gstreamer1.0-plugins-ugly \
    gstreamer1.0-tools
```

Redhat/Centos/Fedora:

```sh
sudo yum install -y python-gstreamer1 gstreamer1-plugins-good \
    gstreamer1-plugins-ugly
```
## Documentation

- Sphinx
- Release Notes

## Services

### Computer Vision

```sh
$ python3 haarcascades.py quintanaroo 5000 172.17.0.1 5101
$ gst-launch-1.0 -v v4l2src device=/dev/video0 ! image/jpeg,width=640, height=480, framerate=30/1 ! rtpjpegpay ! udpsink host=0.0.0.0 port=5001
$ gst-launch-1.0 -v udpsrc port=5101 ! application/x-rtp, media
=video, clock-rate=90000, encoding-name=JPEG, payload=26 ! rtpjpegdepay ! jpegdec ! xvimagesink sync=0
$ docker port infallible_lewin
5000/udp -> 0.0.0.0:5001
```

Docker Host

```
$ gst-launch-1.0 -v v4l2src device=/dev/video0 ! image/jpeg,width=640, height=480, framerate=30/1 ! rtpjpegpay ! udpsink host=192.168.1.86 port=5001
```

Raspberry Pi

```
$ gst-launch-1.0 -v v4l2src device=/dev/video0 ! image/jpeg,width=640, height=480, framerate=30/1 ! rtpjpegpay ! udpsink host=192.168.1.86 port=5001
```
