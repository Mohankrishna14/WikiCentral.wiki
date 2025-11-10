🧰 Step 1: Remove Old Versions (Optional)

```
sudo apt remove docker docker-engine docker.io containerd runc
```

🧩 Step 2: Update Your Package Index

```
sudo apt update
sudo apt install ca-certificates curl gnupg lsb-release -y
```

🔑 Step 3: Add Docker’s Official GPG Key

```
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | \
sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
```

📦 Step 4: Add the Docker Repository

```
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

⚙️ Step 5: Install Docker Engine and Plugins

```
sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin -y
```

🧾 Step 6: Verify the Installation

```
sudo docker --version
```
Expected output:
```
Docker version 27.0.2, build <hash>
```

🚀 Step 7 (Optional): Run Docker Without sudo

To use Docker as a non-root user:

```sudo groupadd docker
sudo usermod -aG docker $USER
newgrp docker
```

🧠 Step 8: Pull an Example Image (OpenVINO Model Server)

```
sudo docker pull openvino/model_server:latest
```

✅ Done!

You now have Docker installed and ready to use.
You can start containers, manage images, or deploy your AI/ML workloads using:

```
docker ps
docker images
docker run <image_name>
```