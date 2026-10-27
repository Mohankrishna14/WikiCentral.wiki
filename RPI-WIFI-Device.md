# Raspberry Pi Standalone Wi-Fi Hotspot + Web Page (DSAL Device)
 
Turn a Raspberry Pi (Debian 13 "trixie", NetworkManager) into a standalone Wi-Fi access point that starts automatically on boot and serves a status web page with nginx.
 
| Setting | Value |
|---|---|
| SSID | `DSAL-DEVICE-001` |
| Password | `Dsal@123` (change this for production) |
| Band / Channel | 2.4 GHz (`bg`) / 6 |
| Pi IP | `192.168.4.1/24` |
| DHCP range | `192.168.4.10 – 192.168.4.254` (handled by NetworkManager's dnsmasq) |
| NetworkManager connection name | `DSAL-Device` |
| Web server | nginx on port 80 |
 
---
 
## 1. Remove any old hotspot connection
 
```bash
sudo nmcli connection down DSAL-Device
sudo nmcli connection delete DSAL-Device
```
 
> If the connection does not exist yet, these commands will print an error. That is safe to ignore.
 
## 2. Create the hotspot connection
 
```bash
sudo nmcli radio wifi on
 
sudo nmcli connection delete DSAL-Device 2>/dev/null || true
 
sudo nmcli connection add \
  type wifi \
  ifname wlan0 \
  con-name DSAL-Device \
  ssid DSAL-DEVICE-001
 
sudo nmcli connection modify DSAL-Device \
  802-11-wireless.mode ap \
  802-11-wireless.band bg \
  802-11-wireless.channel 6 \
  wifi-sec.key-mgmt wpa-psk \
  wifi-sec.psk 'Dsal@123' \
  ipv4.method shared \
  ipv4.addresses 192.168.4.1/24 \
  ipv6.method disabled \
  connection.autoconnect yes
 
sudo nmcli connection up DSAL-Device
```
 
`ipv4.method shared` makes NetworkManager run its own DHCP/DNS (dnsmasq) for connected clients.
 
## 3. Verify the hotspot
 
```bash
ip -4 addr show wlan0
nmcli connection show --active
sudo iw dev wlan0 info
```
 
Expected:
 
- `wlan0` has `inet 192.168.4.1/24`
- `DSAL-Device` is listed as an active `wifi` connection
- `iw` shows `type AP`, `ssid DSAL-DEVICE-001`, `channel 6 (2437 MHz)`
Optional: rescan from the Pi to see your SSID in the list.
 
```bash
sudo nmcli device wifi list --rescan yes ifname wlan0
```
 
> The Pi's own AP will show `0 Mbit/s` and signal `0` in this list; this is normal because it is the local interface.
 
Check NetworkManager logs if anything fails:
 
```bash
sudo journalctl -u NetworkManager -n 60 --no-pager
```
 
A healthy start shows `Started Wi-Fi Hotspot "DSAL-DEVICE-001"` followed by `dnsmasq-manager: starting dnsmasq...` and `Activation: successful, device activated.`
 
## 4. Troubleshooting: radio / regulatory domain
 
Unblock Wi-Fi and confirm the radio and country settings:
 
```bash
sudo rfkill unblock wlan
sudo nmcli radio wifi on
sleep 3
rfkill list
nmcli radio wifi
iw reg get
```
 
- `rfkill list` should show `Soft blocked: no` and `Hard blocked: no`.
- `nmcli radio wifi` should print `enabled`.
- `iw reg get` should show `country IN` (India). Set it via `sudo raspi-config` -> *Localisation Options* -> *WLAN Country* if it is wrong or unset.
Re-activate and re-check:
 
```bash
sudo nmcli connection up DSAL-Device
sleep 5
iw dev wlan0 info
ip -4 addr show wlan0
```
 
> **Note:** If clients cannot see the network, check for congestion with `sudo iw dev wlan0 scan`. Channel 6 is crowded in many offices; channels 1 or 11 are alternatives (change with `802-11-wireless.channel`).
 
## 5. Make the hotspot start automatically
 
Set autoconnect and priority on the connection:
 
```bash
sudo nmcli connection modify DSAL-Device \
  connection.autoconnect yes \
  connection.autoconnect-priority 100 \
  802-11-wireless.mode ap \
  ipv4.method shared \
  ipv4.addresses 192.168.4.1/24
 
sudo systemctl enable NetworkManager
sudo rfkill unblock wlan
sudo nmcli radio wifi on
```
 
Add a systemd service as a boot-time safety net:
 
```bash
sudo tee /etc/systemd/system/dsal-hotspot.service >/dev/null <<'EOF'
[Unit]
Description=DSAL Automatic Wi-Fi Hotspot
Wants=NetworkManager.service
After=NetworkManager.service
Requires=NetworkManager.service
 
[Service]
Type=oneshot
ExecStartPre=/usr/sbin/rfkill unblock wlan
ExecStart=/usr/bin/nmcli radio wifi on
ExecStart=/usr/bin/nmcli connection up DSAL-Device
RemainAfterExit=yes
 
[Install]
WantedBy=multi-user.target
EOF
 
sudo systemctl daemon-reload
sudo systemctl enable dsal-hotspot.service
sudo systemctl start dsal-hotspot.service
sudo systemctl status dsal-hotspot.service --no-pager
```
 
Expected: `Active: active (exited)` and `Connection successfully activated`.
 
## 6. Install nginx
 
```bash
sudo apt update
sudo apt install -y nginx
sudo systemctl enable --now nginx
```
 
## 7. Create the device web page
 
```bash
sudo tee /var/www/html/index.html >/dev/null <<'EOF'
<!DOCTYPE html>
<html>
<head>
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>DSAL IP Device</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f1f5f9;
      margin: 0;
      padding: 40px 20px;
      text-align: center;
    }
    main {
      background: white;
      max-width: 480px;
      margin: auto;
      padding: 30px;
      border-radius: 16px;
      box-shadow: 0 4px 20px #0001;
    }
    h1 { color: #123b67; }
    .status { color: #15803d; font-weight: bold; }
    code { background: #eef2ff; padding: 5px; }
  </style>
</head>
<body>
  <main>
    <h1>DSAL IP Device</h1>
    <p class="status">● Device is online</p>
    <p>Raspberry Pi standalone network device</p>
    <p>Device IP: <code>192.168.4.1</code></p>
    <p>Network: DSAL-DEVICE-001</p>
  </main>
</body>
</html>
EOF
```
 
## 8. Verify the web server
 
```bash
sudo systemctl status nginx --no-pager
curl -I http://127.0.0.1
```
 
Expected: `Active: active (running)` and `HTTP/1.1 200 OK`.
 
## 9. Test from a phone or laptop
 
1. Connect to Wi-Fi **DSAL-DEVICE-001** (password `Dsal@123`).
2. Open **http://192.168.4.1** in a browser.
3. You should see the "DSAL IP Device - Device is online" page.
> The hotspot has no internet access when the Pi is not bridged/routed to an uplink. Some phones show "No internet" and may try to switch back to mobile data; turn off mobile data or choose "Stay connected" if needed.
 
---
 
## Quick reference
 
| Task | Command |
|---|---|
| Start hotspot | `sudo nmcli connection up DSAL-Device` |
| Stop hotspot | `sudo nmcli connection down DSAL-Device` |
| Change password | `sudo nmcli connection modify DSAL-Device wifi-sec.psk 'NewPass'` then `up` again |
| Change channel | `sudo nmcli connection modify DSAL-Device 802-11-wireless.channel 11` then `up` again |
| Hotspot service status | `sudo systemctl status dsal-hotspot.service` |
| nginx restart | `sudo systemctl restart nginx` |
| NetworkManager logs | `sudo journalctl -u NetworkManager -n 60 --no-pager` |
| Edit web page | `sudo nano /var/www/html/index.html` |
 
## Security notes
 
- Change the default password `Dsal@123` before deploying, and avoid committing real passwords to a public repository.
- This setup serves plain HTTP only and is meant for a local, isolated device network.