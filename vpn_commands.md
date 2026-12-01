# Install Pritunl VPN server on Ubuntu 26

## 1. Prepare Ubuntu

```
sudo apt update
sudo apt upgrade -y
sudo apt install -y curl ca-certificates gnupg
```

## 2. Add the MongoDB repository

```
curl -fsSL https://www.mongodb.org/static/pgp/server-8.0.asc \
  | sudo gpg -o /usr/share/keyrings/mongodb-server-8.0.gpg --dearmor --yes

echo "deb [signed-by=/usr/share/keyrings/mongodb-server-8.0.gpg] https://repo.mongodb.org/apt/ubuntu noble/mongodb-org/8.0 multiverse" \
  | sudo tee /etc/apt/sources.list.d/mongodb-org.list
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
sudo ufw allow 22/tcp
sudo ufw allow 443/tcp
sudo ufw allow 1194/udp
sudo ufw status
```

If UFW is not enabled and you intend to use it, review the rules first, then enable it:
```
sudo ufw enable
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
