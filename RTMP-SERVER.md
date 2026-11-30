# CamView on Docker: new device setup

CamView (website + API) and the vehicle cameras (dash cameras, JT808/JT1078)
on a plain Docker device, reachable through ONE public TCP port.

```
Router                         New device (host)                         Docker containers
TCP <PUBLIC_PORT> ──► :39000  sslh ─┬─ camera bytes 7E.. ──────────────► device-server :30808/30081/30084
                                    ├─ RTSP ───────────────────────────► zlmediakit    :30554
                                    └─ HTTP ─► Nginx 127.0.0.1:29080 ─┬─ /         ──► camview :31000 (website)
                                                                      ├─ /api/     ──► camview :31002 (API)
                                                                      └─ /signal/  ──► zlmediakit :30090
UDP 30880 ──────────────────► :30880 ──────────────────────────────────► zlmediakit (WebRTC video)
```

Containers (docker/docker-compose.yml): `database` (MySQL, CamView users and
cameras), `camview` (your CamView image), `mdvr-postgres`, `mdvr-migrate`
(runs once), `device-server`, `zlmediakit`.

## 1. On the current server: make the bundle

```bash
cd ~/mohan/camview_new_23nov2024
bash docker/make-bundle.sh --refresh-mysql     # exports the CamView MySQL data again, packs everything
scp camview-docker-bundle.tgz user@NEW-DEVICE:~
```

The bundle (`camview/`) holds: `docker/` (compose file, setup.sh, MySQL data,
device server + media server images), `mux/` (sslh + Nginx), `mdvr/`
(database migrations, media server config). It contains password hashes:
keep it private.

## 2. On the new device: prerequisites

- Ubuntu 22.04/24.04 with sudo, internet (pulls `mysql:8.0-debian` and `timescale/timescaledb:2.17.2-pg16` the first time)
- Docker with the compose plugin: `docker compose version`
- Your CamView image: `docker pull <your-image>` (must contain the MDVR changes)
- Free ports: 39000, 29080, 31000, 31002, 30808, 30081, 30084, 30083, 30023, 30090, 30554, 30880

## 3. Unpack and fill in the settings

```bash
tar -xzf ~/camview-docker-bundle.tgz -C ~
cd ~/camview/docker
cp .env.example .env
nano .env
```

| Setting | Example | Meaning |
|---|---|---|
| `CAMVIEW_IMAGE` | `deepsightailabs/rpi_image:camview_mdvr_v1` | the image you pulled (`docker images`) |
| `PUBLIC_IP` | `203.110.95.85` | router's public IP |
| `LAN_IP` | `192.168.1.142` | this device's LAN IP (blank = detected) |
| `PUBLIC_PORT` | `30808` | router TCP port forwarded to `LAN_IP:39000` |

Leave the password lines empty: setup.sh generates them on the first run.
Keep `.env` afterwards; the databases are created with those passwords.

## 4. Run the setup

```bash
bash setup.sh
```

It: checks the settings and images; starts all containers (the MySQL data is
loaded on the first start, migrations run once); writes the vehicle-camera
database settings into the CamView container and restarts its API; installs
sslh (:39000) + Nginx (127.0.0.1:29080) on the host (asks for sudo); checks
website, API, live-view signalling and RTSP through sslh; prints the router
and camera settings.

## 5. Router (two rules)

| Protocol | External port | Internal IP | Internal port |
|---|---|---|---|
| TCP | `PUBLIC_PORT` (30808) | `LAN_IP` | 39000 |
| UDP | 30880 | `LAN_IP` | 30880 |

## 6. Camera

- Center Server / Server1: `PUBLIC_IP`, port `PUBLIC_PORT`, protocol JT808, **TCP**
- Video for 4G without delay: main 1280x720 25 fps 1024 kbit/s **CBR**, sub 640x360 25 fps 256 kbit/s CBR, I-frame interval 25
- Alarm video: main stream, 10 s, 1 photo
- SIM: data balance and the right APN (Jio `jionet`, Airtel `airtelgprs.com`, Vi `www`)

## 7. Check

- Office: `http://LAN_IP:39000`  Public: `http://PUBLIC_IP:PUBLIC_PORT`
- RTMP Live View: press Watch live; Main/Sub switch; Playback (SD card); User Management > SIM Info
- Camera connected: `journalctl -u sslh-mux -f` shows `-> 127.0.0.1:30808`; `docker compose logs -f device-server` shows `device authenticated`

## Daily operations

| Task | Command (in `~/camview/docker`) |
|---|---|
| Status | `docker compose ps` ; `systemctl status sslh-mux nginx` |
| Logs | `docker compose logs -f device-server` (camera) / `zlmediakit` (video) / `camview` |
| Restart one service | `docker compose restart device-server` |
| Update the CamView image | set `CAMVIEW_IMAGE` in `.env`, then `bash setup.sh` |
| Back up | `docker compose exec database mysqldump -uroot -p"$MYSQL_ROOT_PASSWORD" --all-databases > backup.sql` and `docker compose exec mdvr-postgres pg_dump -U postgres mdvr > mdvr.sql` |
| Stop everything | `docker compose down` (data stays in `docker/data/`) |

## Troubleshooting

| Problem | Cause / fix |
|---|---|
| `cannot stop container: permission denied` | AppArmor blocks Docker (Ubuntu 24.04 + new Docker). Run `sudo systemctl restart docker` (stops all containers for a moment) or `sudo aa-remove-unknown`, then retry. |
| setup.sh: `image ... is not on this device` | `docker pull` the CamView image; the other two come from `mdvr-images.tar.gz` in the bundle. |
| Login fails / empty CamView | MySQL data is loaded only on the FIRST start. To reload: `docker compose down`, `sudo rm -rf data/mysql`, `bash setup.sh`. |
| Camera never appears in `journalctl -u sslh-mux` | Camera side: SIM data / APN, Server1 IP and port, TCP not UDP, reboot the camera. Test the SIM in a phone: open `http://PUBLIC_IP:PUBLIC_PORT`. |
| Live view "Retrying..." | Router UDP 30880 rule missing; `EXTERNIP` must be ONE IP (`PUBLIC_IP`). |
| Live view delay | 4G upload too small for the main stream: lower its bitrate on the camera (CBR). |
| Port already in use | Another service holds the port: `sudo ss -ltnp | grep :<port>`. |

## Undo the host part

```bash
sudo systemctl disable --now sslh-mux
sudo rm /etc/nginx/sites-enabled/camview && sudo systemctl reload nginx
```
Then remove the two router rules.