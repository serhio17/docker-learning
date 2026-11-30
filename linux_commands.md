## Update repositories
```
sudo apt update
```

## Remove old packages
```
sudo apt remove -y docker.io docker-compose docker-compose-v2 docker-doc podman-docker containerd runc
```

## Update packages and base tools
```
sudo apt update
sudo apt install -y ca-certificates curl
```

## Create a folder for Docker and configure docker keys
```
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

## Add Docker repository to the apt
```
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF
```

## Update repositories
```
sudo apt update
```

## Install docker and docker-compose
```
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

## After installation, verify that Docker is running:
```
sudo systemctl status docker
```

## Configure docker permissions
```
sudo groupadd docker
sudo usermod -aG docker $USER
```

**NOTE**: Log out and log back in so that your group membership is re-evaluated or restart the Linux

## Check docker and docker compose versions
```
docker --version
docker compose version
```

## Create project folder and required files
```
mkdir ima # inventories and material assets
cd ima
vim docker-compose.yml
vim .env
```

## Copy files using curl
```
curl -O https://raw.githubusercontent.com/serhio17/docker-learning/refs/heads/main/docker-compose.yml
curl -O https://raw.githubusercontent.com/serhio17/docker-learning/refs/heads/main/.env.example
cp .env.example .env
```

**NOTE:** Edit .env file and replace values of all variables

## Start docker-compose stack
```
docker compose up -d
```

## Open phpMyAdmin in the local browser

Just click here [http://localhost:8080](http://localhost:8080)

Username is your **MYSQL_USER** from `.env` file and **MYSQL_PASSWORD** is the password
