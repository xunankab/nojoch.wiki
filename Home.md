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

### Computer Vision: HaarCascades

#### v0.01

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

# v0.02

Terminal 1: @ Raspberry Pi: Publisher

```
$ gst-launch-1.0 -v v4l2src device=/dev/video0 ! image/jpeg,width=640, height=480, framerate=30/1 ! rtpjpegpay ! udpsink host=192.168.1.86 port=5001
```

Terminal 2: @ Workstation: Streaming Server

```
$ pwd 
/home/user/Bitol/SoftwareDevelopmentEnvironment/Docker/Services/ComputerVision/Classifiers/HaarCascades
$ docker build -t user/computervision-haarcascades .
$ docker run -it -e DISPLAY=:0 -v /tmp/.X11-unix:/tmp/.X11-unix --device /dev/video0 -p 5001:5000/udp user/computervision-haarcascades
$ python3 haarcascades.py quintanaroo 5000 172.17.0.1 5100
```

Terminal 3: @ Workstation: Viewer

```
$ gst-launch-1.0 -v udpsrc port=5100 ! application/x-rtp, media
=video, clock-rate=90000, encoding-name=JPEG, payload=26 ! rtpjpegdepay ! jpegdec ! xvimagesink sync=0
```

### Computer Vision: Yolo Apoorva Vinod

Terminal 1: @ Raspberry Pi: Publisher

```
$ gst-launch-1.0 -v v4l2src device=/dev/video0 ! image/jpeg,width=640, height=480, framerate=30/1 ! rtpjpegpay ! udpsink host=192.168.1.86 port=5001
```

Terminal 2: @ Workstation: Streaming Server

```
$ pwd 
/home/user/Bitol/SoftwareDevelopmentEnvironment/Docker/Services/ComputerVision/ObjectDetectionApoorvaVinod
$ docker build -t user/computervision-objectdetectionapoorvavinod .
$ docker run -it -e DISPLAY=:0 -v /tmp/.X11-unix:/tmp/.X11-unix --device /dev/video0 -p 5001:5000/udp user/computervision-objectdetectionapoorvavinod
$ python3 main.py quintanaroo 5000 172.17.0.1 5100
```

Terminal 3: @ Workstation: Viewer

```
$ gst-launch-1.0 -v udpsrc port=5100 ! application/x-rtp, media
=video, clock-rate=90000, encoding-name=JPEG, payload=26 ! rtpjpegdepay ! jpegdec ! xvimagesink sync=0
```

### Computer Vision: Yolo

Terminal 1: @ Raspberry Pi: Publisher

```
$ gst-launch-1.0 -v v4l2src device=/dev/video0 ! image/jpeg,width=640, height=480, framerate=30/1 ! rtpjpegpay ! udpsink host=192.168.1.86 port=5001
```

Terminal 2: @ Workstation: Streaming Server

```
$ pwd 
/home/user/Bitol/SoftwareDevelopmentEnvironment/Docker/Services/ComputerVision/ObjectDetection/Yolo
$ docker build -t user/computervision-objectdetectionyolo .
$ docker run -it -e DISPLAY=:0 -v /tmp/.X11-unix:/tmp/.X11-unix --device /dev/video0 -p 5001:5000/udp user/computervision-objectdetectionyolo
$ python3 yolo.py quintanaroo 5000 172.17.0.1 5100
```

Terminal 3: @ Workstation: Viewer

```
$ gst-launch-1.0 -v udpsrc port=5100 ! application/x-rtp, media=video, clock-rate=90000, encoding-name=JPEG, payload=26 ! rtpjpegdepay ! jpegdec ! xvimagesink sync=0
```

## Tello

- [@kodamap Object Traking Tello](https://github.com/kodamap/tellooo)

## To Look At

- [Influx Data Platform](https://docs.influxdata.com/platform/introduction)
- [VAPI Implementation](https://github.com/GNOME/cheese/tree/master/src/vapi)