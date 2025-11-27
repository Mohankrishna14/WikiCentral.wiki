Step:-1  Install openssh-server

```
sudo apt install openssh-server -y
```

```
sudo systemctl status ssh

sudo systemctl status ssh

sudo systemctl start ssh

sudo systemctl enable ssh
```

Verify port 22 is open

```
sudo ss -tlnp | grep 22
```

```
sudo ufw allow ssh
sudo ufw allow 22
sudo ufw status
```
File transfer 
```
rsync -avhP Vedanta_nov12.zip dsal@192.168.1.119:/home/dsal/mohan/
```