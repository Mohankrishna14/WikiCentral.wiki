# Google Drive to Synology NAS Transfer Using rclone

## Overview

This guide explains how to transfer files directly from **Google Drive to a Synology NAS** using `rclone`.

The Ubuntu system acts as the transfer machine.

```text
Google Drive
     │
     │ rclone
     ▼
Ubuntu / Linux
     │
     │ FTP
     ▼
Synology NAS
```

The files are transferred through `rclone`. No temporary local copy of the complete dataset is required.

---

## 1. Requirements

### Ubuntu/Linux system

Example:

```text
Hostname: dsal-nuc12wshi5
User: dsal
```

### Synology NAS

```text
IP Address: 192.168.1.61
DSM Port: 5007
FTP Port: 21
Username: dsal
```

### NAS destination

```text
/common/M/mohan/
```

---

# 2. Install rclone

Update packages:

```bash
sudo apt update
```

Install rclone:

```bash
sudo apt install rclone -y
```

Check the installation:

```bash
rclone version
```

---

# 3. Configure Google Drive

Start the rclone configuration:

```bash
rclone config
```

Select:

```text
n
```

Create a new remote.

Enter:

```text
name> gdrive
```

Select Google Drive:

```text
18
```

The storage type should be:

```text
Google Drive
```

## 3.1 Google Client ID

When asked:

```text
client_id>
```

Press **Enter**.

Leave it blank.

When asked:

```text
client_secret>
```

Press **Enter**.

## 3.2 Google Drive Scope

Select:

```text
scope> 1
```

This provides:

```text
Full access all files, excluding Application Data Folder
```

## 3.3 Service Account

When asked:

```text
service_account_file>
```

Press **Enter**.

Leave it blank.

## 3.4 Advanced Configuration

When asked:

```text
Edit advanced config?
y) Yes
n) No
```

select:

```text
n
```

## 3.5 Google Authentication

When asked:

```text
Use auto config?
y) Yes
n) No
```

On a desktop Ubuntu system, select:

```text
y
```

A browser window will open.

Sign in to the Google account containing the required files and approve the requested permissions.

## 3.6 Shared Drive

When asked:

```text
Configure this as a Shared Drive (Team Drive)?
```

For normal Google Drive / My Drive:

```text
n
```

For a Google Workspace Shared Drive:

```text
y
```

## 3.7 Save Google Drive Remote

When asked:

```text
Keep this "gdrive" remote?
```

select:

```text
y
```

Exit:

```text
q
```

---

# 4. Test Google Drive

List Google Drive folders:

```bash
rclone lsd gdrive:
```

Example output:

```text
40_epochs
CAPGEMINI
Colab Notebooks
Mohan
new_model
weighted_cross_outputs
```

If folders are displayed, Google Drive is successfully configured.

---

# 5. Configure Synology FTP

Start configuration:

```bash
rclone config
```

Select:

```text
n
```

Create a new remote:

```text
name> synology
```

Select:

```text
16
```

This corresponds to:

```text
FTP
```

---

# 6. Synology FTP Configuration

## Host

Use the Synology IP address:

```text
host> 192.168.1.61
```

Using the IP address is recommended if `synologynas.local` cannot be resolved by rclone.

## Username

```text
user> dsal
```

## FTP Port

```text
port> 21
```

## Password

When asked:

```text
y/g/n>
```

select:

```text
y
```

Enter the Synology FTP password.

---

# 7. FTP TLS Configuration

For standard FTP on port 21:

```text
tls> false
```

and:

```text
explicit_tls> false
```

For production environments, FTPS or SFTP should be considered if supported and configured.

---

# 8. Advanced Configuration

When asked:

```text
Edit advanced config?
y) Yes
n) No
```

select:

```text
n
```

Save the remote:

```text
y
```

Exit:

```text
q
```

---

# 9. Verify rclone Remotes

Run:

```bash
rclone listremotes
```

Expected:

```text
gdrive:
synology:
```

Or:

```bash
rclone config
```

Expected:

```text
Current remotes:

Name                 Type
====                 ====
gdrive               drive
synology             ftp
```

---

# 10. Test Synology Connection

Run:

```bash
rclone lsd synology:
```

Expected:

```text
common
public
```

This confirms that rclone can connect to the Synology FTP server.

---

# 11. Verify NAS Destination

Check the target directory:

```bash
rclone lsd "synology:/common/M/mohan"
```

Previously configured subdirectory:

```bash
rclone lsd "synology:/common/M/mohan/Triton_image_tar"
```

If there is no error, the directory is accessible.

---

# 12. Check Google Drive Source

The Google Drive folder to transfer is:

```text
Mohan
```

Check its contents:

```bash
rclone lsd "gdrive:Mohan"
```

Check the total size:

```bash
rclone size "gdrive:Mohan"
```

---

# 13. Copy Complete Mohan Folder

To copy the complete `Mohan` folder from Google Drive to the Synology NAS:

```bash
rclone copy "gdrive:Mohan" "synology:/common/M/mohan" --progress
```

---

# 14. Recommended Large Transfer Command

For large datasets:

```bash
rclone copy "gdrive:Mohan" "synology:/common/M/mohan" \
  --progress \
  --transfers 4 \
  --checkers 4
```

### Options

| Option | Description |
|---|---|
| `--progress` | Displays transfer progress |
| `--transfers 4` | Allows 4 simultaneous file transfers |
| `--checkers 4` | Uses 4 concurrent file checkers |

For slower systems/networks:

```bash
rclone copy "gdrive:Mohan" "synology:/common/M/mohan" \
  --progress \
  --transfers 2 \
  --checkers 2
```

---

# 15. COPY vs MOVE

## Recommended: COPY

Use:

```bash
rclone copy
```

This keeps the original files in Google Drive.

Example:

```bash
rclone copy "gdrive:Mohan" "synology:/common/M/mohan" --progress
```

## Do not use MOVE for backup

Avoid:

```bash
rclone move
```

unless you intentionally want files removed from Google Drive after successful transfer.

---

# 16. Resume an Interrupted Transfer

If the transfer is interrupted, run the same command again:

```bash
rclone copy "gdrive:Mohan" "synology:/common/M/mohan" \
  --progress \
  --transfers 4 \
  --checkers 4
```

rclone will check existing files and continue transferring files that are missing or need updating.

---

# 17. Verify the Transfer

Use:

```bash
rclone check "gdrive:Mohan" "synology:/common/M/mohan"
```

This compares the source and destination.

---

# 18. Check Google Drive Size

```bash
rclone size "gdrive:Mohan"
```

---

# 19. Check NAS Size

```bash
rclone size "synology:/common/M/mohan"
```

Compare the Google Drive and NAS results.

---

# 20. List NAS Files

List files:

```bash
rclone ls "synology:/common/M/mohan"
```

Detailed listing:

```bash
rclone lsl "synology:/common/M/mohan"
```

List directories:

```bash
rclone lsd "synology:/common/M/mohan"
```

---

# 21. Troubleshooting

## 21.1 `synologynas.local` Cannot Be Resolved

Error:

```text
lookup synologynas.local: no such host
```

### Solution

Use the NAS IP address:

```text
192.168.1.61
```

instead of:

```text
synologynas.local
```

Edit the remote:

```bash
rclone config
```

Select:

```text
e
```

Select the `synology` remote and change:

```text
host> 192.168.1.61
```

---

## 21.2 FTP Connection Refused

Check Synology DSM:

```text
Control Panel
    ↓
File Services
    ↓
FTP
```

Make sure FTP is enabled and verify the configured FTP port.

The default FTP port is:

```text
21
```

---

## 21.3 Permission Denied

Make sure the Synology user has read/write permissions for:

```text
/common/M/mohan
```

Check Synology:

```text
Control Panel
    ↓
Shared Folder
    ↓
Permissions
```

Verify that the FTP user has the required permissions.

---

## 21.4 Directory Not Found

Check the directory hierarchy one level at a time:

```bash
rclone lsd synology:
```

Then:

```bash
rclone lsd "synology:/common"
```

Then:

```bash
rclone lsd "synology:/common/M"
```

Then:

```bash
rclone lsd "synology:/common/M/mohan"
```

This helps identify the correct FTP path.

---

# 22. Protect rclone Configuration

rclone stores its configuration here:

```bash
~/.config/rclone/rclone.conf
```

Protect the file:

```bash
chmod 600 ~/.config/rclone/rclone.conf
```

Do not share the contents of this file.

It may contain authentication information such as:

```text
access_token
refresh_token
password
client_secret
```

---

# 23. Useful Commands

### Show remotes

```bash
rclone listremotes
```

### Open configuration

```bash
rclone config
```

### List Google Drive

```bash
rclone lsd gdrive:
```

### List Google Drive Mohan folder

```bash
rclone lsd "gdrive:Mohan"
```

### Check Google Drive size

```bash
rclone size "gdrive:Mohan"
```

### List Synology

```bash
rclone lsd synology:
```

### Check NAS destination

```bash
rclone lsd "synology:/common/M/mohan"
```

### Copy complete folder

```bash
rclone copy "gdrive:Mohan" "synology:/common/M/mohan" \
  --progress \
  --transfers 4 \
  --checkers 4
```

### Verify

```bash
rclone check "gdrive:Mohan" "synology:/common/M/mohan"
```

### Check destination size

```bash
rclone size "synology:/common/M/mohan"
```

---

# 24. Complete Workflow

```text
1. Install rclone
       ↓
2. Configure Google Drive
       ↓
3. Authenticate Google account
       ↓
4. Test gdrive:
       ↓
5. Configure Synology FTP
       ↓
6. Use 192.168.1.61:21
       ↓
7. Test synology:
       ↓
8. Verify /common/M/mohan
       ↓
9. Check Google Drive size
       ↓
10. Copy Mohan folder
       ↓
11. Monitor with --progress
       ↓
12. Run rclone check
       ↓
13. Verify NAS size/files
```

---

# 25. Final Configuration

```text
                 INTERNET / LAN
                       │
                       ▼
                ┌─────────────┐
                │ Google Drive│
                │    Mohan    │
                └──────┬──────┘
                       │
                    rclone
                       │
                       ▼
              ┌─────────────────┐
              │    Ubuntu NUC   │
              │  rclone bridge  │
              └────────┬────────┘
                       │
                    FTP :21
                       │
                       ▼
              ┌─────────────────┐
              │  Synology NAS   │
              │ 192.168.1.61    │
              └────────┬────────┘
                       │
                       ▼
                 /common/M/mohan/
```

---

# 26. Quick Reference

| Component | Configuration |
|---|---|
| Google Drive remote | `gdrive` |
| Synology remote | `synology` |
| NAS IP | `192.168.1.61` |
| DSM port | `5007` |
| FTP port | `21` |
| NAS user | `dsal` |
| Google Drive source | `gdrive:Mohan` |
| NAS destination | `synology:/common/M/mohan` |
| Transfer tool | `rclone` |
| Transfer method | Google Drive → FTP/NAS |
| Recommended operation | `copy` |

## Main Transfer Command

```bash
rclone copy "gdrive:Mohan" "synology:/common/M/mohan" \
  --progress \
  --transfers 4 \
  --checkers 4
```

## Verification Command

```bash
rclone check "gdrive:Mohan" "synology:/common/M/mohan"
```