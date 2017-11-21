
```
docker build -t faas-mobilenet .
```

```
faas-cli deploy --image tf-test --name tf-test --fprocess "python function/handler.py"
```

```
curl localhost:8080/function/tf-test -d "$(echo -n '{"image": "'; base64 20171119165732-01.jpg | tr -d '\n'; echo '"}')"
```



### Run TensorFlow ObjectDetection API from ubuntu:16.04

This section serves as a reference for installing and running TensorFlow ObjectDetection API in the ubuntu:16.04 Docker image.

Start from the ubuntu:16.04 docker image

```
docker run -it ubuntu:16.04 /bin/bash
```

and do the following:

```
apt-get update
apt-get install git
git clone https://github.com/salekd/rpizero_smart_camera3.git
git clone https://github.com/tensorflow/models.git

apt-get install wget
wget http://download.tensorflow.org/models/object_detection/ssd_mobilenet_v1_coco_11_06_2017.tar.gz
tar -zxvf ssd_mobilenet_v1_coco_11_06_2017.tar.gz

apt-get install python-pip python-dev build-essential
pip install tensorflow
pip install Pillow

apt-get install -y protobuf-compiler
cd /models/research/
protoc object_detection/protos/*.proto --python_out=.
export PYTHONPATH=$PYTHONPATH:`pwd`:`pwd`/slim

apt-get install python-tk

cd /rpizero_smart_camera3/
python object_detection_test.py
```