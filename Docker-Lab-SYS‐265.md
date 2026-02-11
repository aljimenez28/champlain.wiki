## Lab Overview

In this lab, I configured an Ubuntu Server host, joined it to an Active Directory domain, installed Docker, validated container functionality, and deployed a WordPress application using Docker Compose. The lab emphasized Linux networking, domain integration, Docker fundamentals, container networking, and troubleshooting port conflicts.

---

## System Information

- Hostname: docker01-alejandra
- OS: Ubuntu 24.04 LTS
- Domain: alejandra.local
- Domain Controller: ad01 (10.0.5.5)
- Gateway: 10.0.5.2
- Host IP: 10.0.5.12

---

## Part 1 – Network Configuration

### Step 1: Identify Network Interface

Before configuring a static IP, I verified the correct network interface name.

```bash
ip link
```

Problem encountered:

* The interface name was assumed to be ens160, but the actual interface was ens18.

Fix:

* Updated the Netplan configuration to use ens18.


### Step 2: Configure Static IP with Netplan

Edited the Netplan configuration file:

```bash
sudo vi /etc/netplan/00-installer-config.yaml
```

Configuration used:

```bash
network:
  version: 2
  renderer: networkd
  ethernets:
    ens18:
      dhcp4: no
      addresses:
        - 10.0.5.12/24
      routes:
        - to: default
          via: 10.0.5.2
      nameservers:
        addresses:
          - 10.0.5.5
        search:
          - alejandra.local
```

Applied the configuration:

```bash
sudo netplan generate
sudo netplan apply
```

Verification:
```bash
ip addr show ens18
ip route
```
Problem: No Network Connectivity

Symptoms:

* Pings failed with “network unreachable”

* No IPv4 address assigned

Cause:

* Incorrect interface name and missing DNS search domain

Fix:

* Corrected interface name

* Added search: alejandra.local to enable proper DNS resolution

## Part 2 – Joining the Active Directory Domain

### Step 3: Install Required Domain Packages

```bash
sudo apt update

sudo apt install -y \
realmd \
sssd \
sssd-tools \
libnss-sss \
libpam-sss \
adcli \
samba-common-bin \
oddjob \
oddjob-mkhomedir
```

### Step 4: Verify DNS and Domain Discovery

DNS verification:

```bash
resolvectl status
nslookup alejandra.local
nslookup -type=SRV _ldap._tcp.alejandra.local
```

Problem encountered:

* `realm discover` failed with “no such realm found”

Cause:

* DNS SRV records could not be resolved without a search domain

Fix:

* Added `search: alejandra.local` to Netplan

* Restarted networking

---

### Step 5: Discover and Join the Domain

```bash
realm discover alejandra.local
sudo realm join alejandra.local -U alejandra.jimenez-ad
```

Verification:

```bash
realm list
id alejandra.jimenez-ad@alejandra.local
```

---

### Step 6: Enable Home Directory Creation and Sudo Access

```bash
sudo pam-auth-update --enable mkhomedir
sudo systemctl restart sssd
```

Granted sudo access to Domain Admins:

```bash
sudo visudo
```

Added:

```bash
%domain\ admins@alejandra.local ALL=(ALL) ALL
```

---

## Part 3 – Docker Installation
### Step 7: Install Docker (Ubuntu Method)

Installed Docker from the official repository.

```bash
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin
```

Enabled and started Docker:

```bash
sudo systemctl enable docker
sudo systemctl start docker
```

Verification:

```bash
systemctl status docker
docker version
```

---

### Problem: Permission Denied Accessing Docker Socket

Error:

* Docker client could not connect to daemon without sudo

Fix:

* Added user to the docker group

```bash
sudo usermod -aG docker alejandra
newgrp docker
```

Verification:

```bash
docker version
```

---

## Part 4 – Docker Validation and Kernel Comparison
### Step 8: Run Hello World Container

```bash
docker run hello-world
```

This verified:

* Docker daemon was running

* Images could be pulled

* Containers could execute successfully

### Step 9: Compare Host and Container Kernels

Host OS and kernel:

```bash
cat /etc/lsb-release
uname -a
```

Started an interactive Ubuntu container:

```bash
docker run -it ubuntu /bin/bash
```

Inside the container:

```bash
uname -a
```

Observation:

* The container reported the same kernel version as the host, demonstrating that containers share the host kernel.

## Part 5 – Docker Networking Demo (Deliverable 9)
### Step 10: Run a Web Container

```bash
docker run -d -P docker/getting-started
docker ps
```


Identified the mapped host port from docker ps and accessed the web app using:
```bash
http://docker01-alejandra:8080
```

## Part 6 – WordPress Deployment with Docker Compose (Deliverable 10)
### Step 11: Create Docker Compose File

```bash
mkdir ~/wordpress
cd ~/wordpress
nano docker-compose.yml
```

Compose configuration:

```bash
services:
  db:
    image: mariadb:10.6
    restart: always
    environment:
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wordpress
      MYSQL_PASSWORD: wordpress
      MYSQL_ROOT_PASSWORD: rootpass
    volumes:
      - db_data:/var/lib/mysql

  wordpress:
    image: wordpress:latest
    restart: always
    ports:
      - "8080:80"
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_USER: wordpress
      WORDPRESS_DB_PASSWORD: wordpress
      WORDPRESS_DB_NAME: wordpress
    depends_on:
      - db

volumes:
  db_data:

```

Started the stack:

```bash
docker compose up -d
docker ps
```

Problem: WordPress Showing Nginx Welcome Page

Cause:

* Another nginx container was already bound to port 8080

Fix:

* Identified port ownership using docker ps

* Stopped the conflicting container

```bash
docker stop <container_id>
```

Restarted WordPress stack:
```bash
docker compose up -d
```

### Step 12: Complete WordPress Installation

Accessed WordPress at:
```bash
http://docker01-alejandra:8080
```

Completed setup and created a page containing:

* Course name

* My name

This satisfied the final deliverable.

---

### Key Takeaways

* Correct interface naming and DNS search domains are critical on Ubuntu

* Active Directory discovery depends on DNS SRV records

* Docker permissions require proper group membership

* Containers share the host kernel

* Port conflicts are common and easily identified with docker ps

* Docker Compose simplifies multi-container application deployment