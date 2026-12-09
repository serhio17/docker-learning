# Install Pritunl VPN server on Ubuntu 26

## 1. Prepare Ubuntu

```
sudo apt update
sudo apt upgrade -y
sudo apt install -y curl ca-certificates gnupg
```

## 2. Add the MongoDB repository

Remove `mongodb-org.list` if exists
```
sudo rm -f /etc/apt/sources.list.d/mongodb-org.list
```

Add new apt source
```
curl -fsSL https://www.mongodb.org/static/pgp/server-8.0.asc \
  | sudo gpg -o /usr/share/keyrings/mongodb-server-8.0.gpg --dearmor --yes

echo "deb [arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-8.0.gpg] https://repo.mongodb.org/apt/ubuntu resolute/mongodb-org/8.0 multiverse" \
  | sudo tee /etc/apt/sources.list.d/mongodb-org-8.0.list
```

## 3. Add OpenVPN repository

```
curl -fsSL https://swupdate.openvpn.net/repos/repo-public.gpg \
  | sudo gpg -o /usr/share/keyrings/openvpn-repo.gpg --dearmor --yes

echo "deb [signed-by=/usr/share/keyrings/openvpn-repo.gpg] https://build.openvpn.net/debian/openvpn/stable noble main" \
  | sudo tee /etc/apt/sources.list.d/openvpn.list
```

## 4. Add Pritunl repository

```
curl -fsSL https://raw.githubusercontent.com/pritunl/pgp/master/pritunl_repo_pub.asc \
  | sudo gpg -o /usr/share/keyrings/pritunl.gpg --dearmor --yes

echo "deb [signed-by=/usr/share/keyrings/pritunl.gpg] https://repo.pritunl.com/stable/apt noble main" \
  | sudo tee /etc/apt/sources.list.d/pritunl.list
```

Refresh package lists and check package availability:
```
sudo apt update

# Confirm that APT sees an AMD64 Pritunl candidate
apt-cache policy pritunl
```

If apt update reports that the Pritunl repository does not support amd64, stop and investigate the repository configuration rather than trying to force the installation.

## 5. Install Pritunl, MongoDB, OpenVPN and WireGuard

```
sudo apt update
sudo apt install -y pritunl openvpn mongodb-org wireguard wireguard-tools
```

## 6. Enable and start services

```
sudo systemctl enable mongod pritunl
sudo systemctl start mongod pritunl

sudo systemctl status mongod --no-pager
sudo systemctl status pritunl --no-pager
```

## 7. Verify installation and retrieve initial credentials

```
pritunl version
sudo pritunl setup-key
sudo pritunl default-password
```

Open the management UI:
```
https://YOUR_SERVER_IP
```

Enter the setup key in the initial setup screen. The default MongoDB URI for a local MongoDB installation is:
```
mongodb://localhost:27017/pritunl
```

Use the generated default administrator credentials to sign in, then immediately change the administrator password.

## 8. Configure firewall

```
# Allow VPN connection
sudo ufw allow 16667/udp

# Allow phpMyAdmin connection

sudo ufw allow from 10.18.124.0/22 to any port 8080 proto tcp

# Allow MySQL direct connection
sudo ufw allow from 10.18.124.0/22 to any port 3306 proto tcp

# Allow https connection
sudo ufw allow 443/tcp

# Check firewall status
sudo ufw status numbered

# Enable Firewall
sudo ufw enable

# Disable Firewall (if needed)
sudo ufw disable
```

If UFW is not enabled and you intend to use it, review the rules first, then enable it:
```
sudo ufw enable
```

## 9. Set SSO cache timeout

```
sudo pritunl set app.sso_client_cache_timeout 3600
sudo pritunl set app.sso_cache_timeout 3600
```

## Troubleshooting commands

```
# Pritunl logs
sudo journalctl -u pritunl -n 100 --no-pager

# MongoDB logs
sudo journalctl -u mongod -n 100 --no-pager

# Listening sockets
sudo ss -tulpn

# APT package candidate
apt-cache policy pritunl

# System clock (incorrect time can break APT metadata validation and TLS)
timedatectl status
```


## Fixes

Reinstall GPG
```
sudo rm -f /usr/share/keyrings/mongodb-server-8.0.gpg

curl -fsSL https://pgp.mongodb.com/server-8.0.asc \
  | sudo gpg --dearmor -o /usr/share/keyrings/mongodb-server-8.0.gpg

sudo chmod 644 /usr/share/keyrings/mongodb-server-8.0.gpg
```

Check GPG key
```
gpg --show-keys --with-fingerprint /usr/share/keyrings/mongodb-server-8.0.gpg
```

Check repository
```
sudo cat /etc/apt/sources.list.d/mongodb-org-8.0.list
```

Check updates
```
sudo apt clean
sudo apt update
```

## Fix 1

```
cat /etc/apt/sources.list.d/mongodb-org-8.0.list
ls -lh /var/lib/apt/lists/*mongodb*
dpkg --print-architecture
curl -I https://repo.mongodb.org/apt/ubuntu/dists/resolute/mongodb-org/8.0/InRelease
apt-cache search mongodb-org
```

## Fix 2

```
grep -E '^(Package|Version|Architecture):' \
  /var/lib/apt/lists/*mongodb*Packages | head -100

apt-cache policy mongodb-org
apt-cache policy mongodb-org-server
apt-cache policy mongodb-mongosh
```

## Fix 3 - replace MongoDB 8.0 to 9.0

```
sudo rm -f /etc/apt/sources.list.d/mongodb-org-8.0.list
sudo rm -f /usr/share/keyrings/mongodb-server-8.0.gpg

curl -fsSL https://pgp.mongodb.com/server-9.asc -o /tmp/mongodb-server-9.asc

gpg --show-keys --with-fingerprint /tmp/mongodb-server-9.asc

sudo gpg --dearmor --yes \
  -o /usr/share/keyrings/mongodb-server-9.gpg /tmp/mongodb-server-9.asc

sudo chmod 644 /usr/share/keyrings/mongodb-server-9.gpg

gpg --show-keys --with-fingerprint /usr/share/keyrings/mongodb-server-9.gpg

echo "deb [arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-9.0.gpg] https://repo.mongodb.org/apt/ubuntu resolute/mongodb-org/9.0 multiverse" \
  | sudo tee /etc/apt/sources.list.d/mongodb-org-9.0.list

sudo apt update

apt-cache policy mongodb-org
```

## Fix 4
```
echo "deb [arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-9.gpg] https://repo.mongodb.org/apt/ubuntu resolute/mongodb-org/9.0 multiverse" \
  | sudo tee /etc/apt/sources.list.d/mongodb-org-9.0.list

sudo apt update
apt-cache policy mongodb-org
```

## Fix 5
```
uname -r
cat /proc/version_signature
uname -v
mongod --version
sudo journalctl -u mongod -n 30 --no-pager -l
```

## Fix 6 - Update kernel

```
sudo apt update
sudo apt full-upgrade -y
```

Check available Kernel versions:
```
apt policy linux-generic linux-image-generic
```

Install linux-generic:
```
sudo apt install -y linux-generic
```

Reboot Ubuntu:
```
sudo reboot
```

Check Kernel version:
```
uname -r
cat /proc/version_signature
```

`7.0.14` is expected version

Start MongoDB:
```
sudo systemctl restart mongod
sudo systemctl status mongod
```

Run test query:
```
mongosh --eval 'db.adminCommand({ ping: 1 })'
```
`{ ok: 1 }` is expected output
