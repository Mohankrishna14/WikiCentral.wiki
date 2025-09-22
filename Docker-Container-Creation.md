
**Docker Container Creation**

Step:-1
```
docker run -it --name model_eval_container ubuntu:22.04 bash
```
Step:-2 

```
apt update && apt install -y \
    libgl1 \
    libglib2.0-0 \
    ffmpeg \
    python3-dev \
    build-essential

pip install opencv-contrib-python
apt-get update && apt-get install -y libsm6 libxext6 libxrender-dev


apt update
apt install -y software-properties-common
add-apt-repository ppa:deadsnakes/ppa
apt update

apt install -y python3.8 python3.8-venv
```