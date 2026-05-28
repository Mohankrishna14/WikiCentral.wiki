# 1. Update your system
```
sudo apt update && sudo apt upgrade -y
```
# 2. Download AMD's official installer
```
wget https://repo.radeon.com/amdgpu-install/latest/ubuntu/jammy/amdgpu-install_*.deb
```
# 3. Install it
```
sudo apt install ./amdgpu-install_*.deb
```
# 4. Install ROCm + GPU drivers
```
sudo amdgpu-install --usecase=rocm
```
# 5. Add your user to the render & video groups
```
sudo usermod -aG render,video $LOGNAME
```
# 6. Reboot
```
sudo reboot
```