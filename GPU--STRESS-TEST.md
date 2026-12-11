```
watch -n 1 nvidia-smi
```
**Create CUDA Docker Container**

```
docker run --gpus all -it --name gpu-stress \
nvidia/cuda:12.1.1-devel-ubuntu22.04 bash
```

**Install GPU-Burn**
**Inside the container:**

```
apt update
apt install -y git make g++

git clone https://github.com/wilicc/gpu-burn.git

cd gpu-burn

make
```
**Run GPU Stress Test**
**10-minute test:**

```
./gpu_burn 600
```

**Monitor GPU During Testing**

```
watch -n 1 nvidia-smi
```

**Detailed monitoring:**

```
nvidia-smi \
--query-gpu=name,temperature.gpu,utilization.gpu,memory.used,memory.total,power.draw,power.limit,clocks.gr \
--format=csv \
-l 1
```

**Check NVIDIA Driver Errors**
**Run on Ubuntu host:**

```
sudo dmesg -T | grep -iE "NVRM|Xid|GPU has fallen off"
```
**Verify GPU After Testing**
```
nvidia-smi
```