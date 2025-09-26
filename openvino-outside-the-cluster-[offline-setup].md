
---

# 🧠 Deploying Models with OpenVINO Model Server Host level (OVMSHL)

## 1. Pull the Latest OpenVINO Docker Image

Run the following command to download the latest OpenVINO Model Server image:

```bash
sudo docker pull openvino/model_server:latest
```

---

## 2. Organize Your Models

Place all your models inside the `/models` directory on your host machine. The folder structure should look like this:

![Model Directory Structure](https://github.com/user-attachments/assets/46f17780-650a-405c-bb98-5b500a2f6051)

---

## 3. Create `config.json`

Inside the `/models` directory, create a `config.json` file with the following structure:

```json
{
  "model_config_list": [
    {
      "config": {
        "name": "model1",
        "base_path": "/models/model1",
        "plugin_config": {
          "INFERENCE_NUM_THREADS": "2",
          "ENABLE_CPU_RESERVATION": "true",
          "ENABLE_CPU_PINNING": "true"
        }
      }
    },
    {
      "config": {
        "name": "model2",
        "base_path": "/models/model2",
        "plugin_config": {
          "INFERENCE_NUM_THREADS": "2",
          "ENABLE_CPU_RESERVATION": "true",
          "ENABLE_CPU_PINNING": "true"
        }
      }
    }
  ]
}
```

---

## 4. Run the OpenVINO Model Server

Use the following Docker command to start the model server:

```bash
sudo docker run --rm --shm-size=23g --ulimit memlock=-1 --ulimit stack=67108864 --name openvino_model_server -v /home/dsal/models:/models -p 900:9000 -p 811:8000 openvino/model_server:latest   --port 9000 --rest_port 8000 --log_level DEBUG  --config_path  /models/config.json
```

---

## 5. Update Application Settings

After running the OpenVINO Model Server, configure your application settings:

- Open your app’s `settings.ini` file.
- Locate the `[Model]` section.
- Set the `IP` to the host where OVMS is running (e.g., `127.0.0.1`).
- Ensure the port is set to `900`.

---

## 6. Setup Auto-Start with Crontab (Triton Example)

### a) Become Root
```bash
sudo su
```

### b) Create the Startup Script
Edit the script file:
```bash
nano /root/reboot.sh
```

Paste the following command to start Triton in a `tmux` session:

```bash
tmux new-session -d -s openvino 'sudo docker run --rm --shm-size=23g --ulimit memlock=-1 --ulimit stack=67108864 --name openvino_model_server -v /home/dsal/models:/models -p 900:9000 -p 811:8000 openvino/model_server:latest   --port 9000 --rest_port 8000 --log_level DEBUG  --config_path  /models/config.json'
```

Make the script executable:
```bash
chmod +x /root/reboot.sh
```

### c) Add Crontab Entry

Edit the root crontab:
```bash
sudo crontab -e
```

Add this line to run the script at system boot:
```
@reboot bash /root/reboot.sh
```

Save and exit. Reboot the system to verify that Triton starts automatically.

---

## 7. Run Docker Without `sudo`

### a) Check Docker Group Membership

```bash
groups $USER
```

If `docker` is not listed, add your user to the group:

```bash
sudo usermod -aG docker $USER
```

### b) Apply Group Change

```bash
newgrp docker
```

### c) Verify

You should now be able to list Docker containers without using `sudo`:

```bash
docker ps
```

---

