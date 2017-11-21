This wiki explains how to deploy a serverless function for **TensorFlow Object Detection API** with the **SSD MobileNet v1** model, using **OpenFaaS** and starting from the **resin/rpi-raspbian** Docker image.
This image is part of the base image series for IoT devices by https://resin.io/?ref=dockerhub

https://hub.docker.com/r/resin/rpi-raspbian/



***
### Serverless function for TensorFlow Object Detection API

Follow the installation instructions in https://github.com/salekd/rpizero_smart_camera3/wiki/First-serverless-Python-function-with-OpenFaaS

Build a Docker image for the serverless function.

```
docker build -t faas-mobilenet-rpizero -f Dockerfile.rpizero .
```

Unfortunately, this fails with the error below.

```
Get:112 http://archive.raspbian.org/raspbian/ jessie/main python-tk armhf 2.7.8-2 [23.3 kB]
Fetched 75.9 MB in 1h 25min 17s (14.8 kB/s)
E: Failed to fetch http://archive.raspbian.org/raspbian/pool/main/p/patch/patch_2.7.5-1_armhf.deb  Connection failed
E: Unable to fetch some archives, maybe run apt-get update or try with --fix-missing?
The command '/bin/sh -c apt-get update && apt-get install -y     curl     git     protobuf-compiler     python-pip python-dev build-essential     python-tk     wget     libblas-dev liblapack-dev libatlas-base-dev gfortran python-setuptools     && git clone https://github.com/tensorflow/models.git     && cd /models/research/     && protoc object_detection/protos/*.proto --python_out=.     && cd /     && wget http://download.tensorflow.org/models/object_detection/ssd_mobilenet_v1_coco_11_06_2017.tar.gz     && tar -zxvf ssd_mobilenet_v1_coco_11_06_2017.tar.gz' returned a non-zero code: 100
```