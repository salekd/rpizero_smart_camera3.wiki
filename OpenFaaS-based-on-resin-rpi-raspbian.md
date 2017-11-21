resin/rpi-raspbian

```
Get:112 http://archive.raspbian.org/raspbian/ jessie/main python-tk armhf 2.7.8-2 [23.3 kB]
Fetched 75.9 MB in 1h 25min 17s (14.8 kB/s)
E: Failed to fetch http://archive.raspbian.org/raspbian/pool/main/p/patch/patch_2.7.5-1_armhf.deb  Connection failed
E: Unable to fetch some archives, maybe run apt-get update or try with --fix-missing?
The command '/bin/sh -c apt-get update && apt-get install -y     curl     git     protobuf-compiler     python-pip python-dev build-essential     python-tk     wget     libblas-dev liblapack-dev libatlas-base-dev gfortran python-setuptools     && git clone https://github.com/tensorflow/models.git     && cd /models/research/     && protoc object_detection/protos/*.proto --python_out=.     && cd /     && wget http://download.tensorflow.org/models/object_detection/ssd_mobilenet_v1_coco_11_06_2017.tar.gz     && tar -zxvf ssd_mobilenet_v1_coco_11_06_2017.tar.gz' returned a non-zero code: 100
```