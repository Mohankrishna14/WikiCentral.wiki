# AMD GPU Driver Installation Guide for Ubuntu

---

## Table of Contents

- [Step 1 — Disable Wayland](#step-1--disable-wayland)
- [Step 2 — Check for Conflicting Drivers](#step-2--check-for-conflicting-drivers)
- [Step 3 — Update Kernel Initramfs](#step-3--update-kernel-initramfs)
- [Step 4 — Reboot](#step-4--reboot)
- [Removing Previous Versions of AMD Drivers](#removing-previous-versions-of-amd-drivers)
- [Step 6 — AMD Driver Installation](#step-6--amd-driver-installation)
- [Step 7 — Reboot](#step-7--reboot)
- [Step 8 — Verify Driver Installation](#step-8--verify-driver-installation)
- [Step 9 — Install ROCm Toolkit](#step-9--install-rocm-toolkit)
- [Step 10 — Verify ROCm Toolkit](#step-10--verify-rocm-toolkit)
- [Step 11 — Install AMD Container Toolkit](#step-11--install-amd-container-toolkit)
- [Verify AMD Container Toolkit by Running GPU Containers](#verify-amd-container-toolkit-by-running-gpu-containers)

---

### AMD Driver Update Guideline for Ubuntu

1. Make `WaylandEnable=false`

```bash
nano /etc/gdm3/custom.conf
```

> Uncomment the line: `WaylandEnable=false`

---

## Step 2 — Check for Conflicting Drivers

2. Check for `radeon` legacy drivers

```bash
lsmod | grep amdgpu
lsmod | grep radeon
```

*If any `radeon` legacy drivers are found, blacklist them using the below commands. Otherwise not needed.*

```bash
sudo nano /etc/modprobe.d/blacklist-amdgpu.conf
```

> ⚠️ Only blacklist `radeon` (legacy). Do **NOT** blacklist `amdgpu` — that is the driver we need.

---

## Step 3 — Update Kernel Initramfs

3. Command to update kernel

```bash
sudo update-initramfs -u
```

---

## Step 4 — Reboot

4. Reboot the device

```bash
sudo reboot
```

---

## Removing Previous Versions of AMD Drivers

5. Remove previous AMD driver versions and data

```bash
sudo apt remove amdgpu-* rocm-* -y
```

```bash
sudo apt purge amdgpu-* rocm-* -y
```

```bash
sudo apt autoremove
```

```bash
sudo apt autoclean
```

---

## Step 6 — AMD Driver Installation

6. Add AMD ROCm Repository

```bash
sudo mkdir --parents --mode=0755 /etc/apt/keyrings
```

```bash
wget https://repo.radeon.com/rocm/rocm.gpg.key -O - | \
  gpg --dearmor | \
  sudo tee /etc/apt/keyrings/rocm.gpg > /dev/null
```

Add the repo source *(Ubuntu 22.04 Jammy)*:

```bash
echo "deb [arch=amd64 signed-by=/etc/apt/keyrings/rocm.gpg] \
  https://repo.radeon.com/amdgpu/latest/ubuntu jammy main" \
  | sudo tee /etc/apt/sources.list.d/amdgpu.list
```

```bash
echo "deb [arch=amd64 signed-by=/etc/apt/keyrings/rocm.gpg] \
  https://repo.radeon.com/rocm/apt/debian jammy main" \
  | sudo tee /etc/apt/sources.list.d/rocm.list
```

```bash
sudo apt update
```

*(i) Auto installing*

```bash
sudo apt install amdgpu-dkms rocm -y
```

Add your user to the required groups:

```bash
sudo usermod -aG render,video $LOGNAME
```

---

## Step 7 — Reboot

7. Reboot the system

```bash
sudo reboot
```

---

## Step 8 — Verify Driver Installation

8. Check for driver installation

```bash
rocm-smi
```

---

## Step 9 — Install ROCm Toolkit

9. Install ROCm Toolkit

```bash
sudo apt install rocm-dev rocm-libs -y
```

---

## Step 10 — Verify ROCm Toolkit

10. Check for ROCm Toolkit installation

```bash
hipcc --version
```

```bash
rocminfo | grep "Agent"
```

---

## Step 11 — Install AMD Container Toolkit

11. Install AMD Container Toolkit  
*Ref: https://rocm.docs.amd.com/projects/install-on-linux/en/latest/how-to/docker.html*

```bash
sudo apt install rocm-docker -y
```

Configure Docker runtime for AMD:

```bash
sudo tee /etc/docker/daemon.json <<'EOF'
{
  "default-runtime": "runc",
  "runtimes": {
    "rocm": {
      "path": "/usr/bin/docker-runc",
      "runtimeArgs": []
    }
  }
}
EOF
```

```bash
sudo systemctl restart docker
```

```bash
sudo apt full-upgrade -y
```

---

## Verify AMD Container Toolkit by Running GPU Containers

1. Checking `rocm-smi` inside the container

```bash
sudo docker run -it \
  --device=/dev/kfd \
  --device=/dev/dri \
  --group-add video \
  --group-add render \
  rocm/rocm-terminal \
  rocm-smi
```

2. Checking `rocminfo` inside the container

```bash
sudo docker run -it \
  --device=/dev/kfd \
  --device=/dev/dri \
  --group-add video \
  --group-add render \
  rocm/rocm-terminal \
  rocminfo
```
