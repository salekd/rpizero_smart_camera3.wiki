```
docker run -i -t -v $(pwd):/santa ubuntu:16.04 /bin/bash
```

```
apt-get update
apt-get install -y git
git clone https://github.com/salekd/rpizero_smart_camera3.git
git clone https://github.com/tensorflow/models.git

apt-get install -y wget
wget http://download.tensorflow.org/models/object_detection/ssd_mobilenet_v1_coco_11_06_2017.tar.gz
tar -zxvf ssd_mobilenet_v1_coco_11_06_2017.tar.gz

apt-get install -y python-pip python-dev build-essential
pip install tensorflow
pip install Pillow
pip install matplotlib

apt-get install -y protobuf-compiler
cd /models/research/
protoc object_detection/protos/*.proto --python_out=.
export PYTHONPATH=$PYTHONPATH:`pwd`:`pwd`/slim

apt-get install -y python-tk

python /models/research/object_detection/train.py \
--logtostderr \
--pipeline_config_path=ssd_mobilenet_v1_coco.config\
--train_dir=train_dir

python /models/research/object_detection/export_inference_graph.py \
--input_type image_tensor \
--pipeline_config_path train_dir/pipeline.config \
--trained_checkpoint_prefix train_dir/model.ckpt-1000 \
--output_directory ssd_mobilenet_santa