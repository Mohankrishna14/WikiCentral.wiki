# Kubernetes Certificate Renewal

## Overview
Kubernetes certificates secure communication between cluster components and require periodic renewal to maintain security and functionality.

Certificates typically have a 1-year validity period by default.

## Certificate Renewal Commands

### Check current certificate expiration dates:
```bash
sudo kubeadm certs check-expiration
```

### Renew all certificates managed by kubeadm:
```bash
sudo kubeadm certs renew all
```

### Verify successful renewal:
```bash
sudo kubeadm certs check-expiration
```

## Restart Services After Renewal

### In case of Docker setup:
```bash
sudo systemctl restart docker
sudo systemctl restart kubelet
sudo reboot
```

### In case of nerdctl or containerd setup:
```bash
sudo systemctl restart nerdctl
sudo systemctl restart kubelet
sudo reboot
```
### If Still you're facing issue, try the below command just re-update the config files
```
rm -rf $HOME/.kube/config
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

Pods 
```
k get pods
```
Permission
```
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

