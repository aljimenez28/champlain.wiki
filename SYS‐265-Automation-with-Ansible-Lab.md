## Overview
This lab covered setting up an Ansible automation environment across a heterogeneous server environment consisting of:
- **controller-alejandra** (Ubuntu) — 10.0.5.90 — the Ansible controller
- **ansible01-alejandra** (Rocky Linux) — 10.0.5.91 — managed node
- **ansible02-alejandra** (Rocky Linux) — 10.0.5.92 — managed node
- **mgmt01-alejandra** (Windows) — management workstation
- **wks01-alejandra** (Windows) — workstation node

---

## Part 1 — VM Configuration & User Setup

### Setting Up the deployer User

The lab required a local sudo user named `deployer` on all three Linux machines (controller, ansible01, ansible02).

**Problem:** When attempting to create the deployer user on ansible01 and ansible02, the system returned:
```
useradd: user 'deployer' already exists
```
The `users` command only showed the named user account, not deployer.

**Diagnosis:** Running `id deployer` returned user info, and `getent passwd deployer` confirmed the account existed locally with UID 1000 and a home directory — it had been created as part of the VM provisioning template. The account was local, not domain-pulled.

**Resolution:** No action needed for user creation. Just verified sudo access:
```bash
getent passwd deployer
# Output: deployer:x:1000:1000:deployer:/home/deployer:/bin/bash

sudo -l -U deployer
# Output: User deployer may run the following commands... (ALL) ALL
```

---

### Fixing the IP Address on controller (Ubuntu)

**Problem:** controller-alejandra had the wrong IP (`10.0.5.153`) assigned via DHCP. mgmt01 could not SSH in. The `nmcli con mod ens18` command failed with:
```
Error: unknown connection 'ens18'.
```
This was because Ubuntu uses **Netplan** instead of NetworkManager for network configuration.

**Fix:** Edited the Netplan config:
```bash
sudo nano /etc/netplan/00-installer-config.yaml
```
```yaml
network:
  version: 2
  ethernets:
    ens18:
      dhcp4: no
      addresses: [10.0.5.90/24]
      routes:
        - to: default
          via: 10.0.5.2
      nameservers:
        addresses: [10.0.5.5]
```
```bash
sudo netplan apply
```

**Secondary Problem:** After applying, both the old DHCP IP (`10.0.5.153`) and new static IP (`10.0.5.90`) were assigned simultaneously. The old IP showed as a secondary dynamic address.

**Fix:** Manually removed the old IP:
```bash
sudo ip addr del 10.0.5.153/24 dev ens18
ip a show ens18
# Confirmed only 10.0.5.90 remains
```

---

## Part 2 — Flight Check (Deliverable 1 & 2)

### Deliverable 1 — SSH from mgmt01 to controller, DNS lookup and pings
From mgmt01, SSH into controller and run:
```bash
nslookup controller-alejandra ad01-alejandra
ping -c1 ansible01-alejandra
ping -c1 ansible02-alejandra
ping -c1 champlain.edu
```

### Deliverable 2 — Switch to deployer user and elevate to root
```bash
sudo su - deployer
sudo -i
```

---

## Part 3 — Installing Ansible (Deliverable 3)

Ansible is only installed on **controller** (Ubuntu), not on the managed nodes.

**Problem:** Attempted to install Ansible on ansible01 (Rocky Linux) using `apt`, which failed because Rocky Linux uses `dnf`, not `apt`. Ansible does not need to be installed on managed nodes anyway.

**Fix:** Ran the install command on controller-alejandra instead:
```bash
sudo apt install ansible sshpass python3-paramiko
ansible --version
```

---

## Part 4 — Sudoers File & SSH Key Setup

### Create /etc/sudoers.d/sys265 on all Linux systems
On controller, ansible01, and ansible02:
```bash
sudo nano /etc/sudoers.d/sys265
```
Add the following line:
```
deployer    ALL=(ALL)    NOPASSWD: ALL
```

### Generate RSA Keypair as deployer on controller
```bash
sudo su - deployer
ssh-keygen -t rsa
# Press Enter to accept default location: /home/deployer/.ssh/id_rsa
# Enter a passphrase when prompted
```

### Copy Public Key to ansible01 and ansible02
```bash
ssh-copy-id deployer@ansible01-alejandra
ssh-copy-id deployer@ansible02-alejandra
```

### Set Up ssh-agent
**Problem:** Running `ssh-add -t 14400` before starting ssh-agent returned:
```
Could not open a connection to your authentication agent.
```

**Problem 2:** Running `sudo ssh-add -t 14400` also failed because `sudo` runs as root, but the agent was running as the deployer user.

**Fix:** Run `eval $(ssh-agent)` first to start the agent, then run `ssh-add` without sudo:
```bash
eval $(ssh-agent)
ssh-add -t 14400
# Enter passphrase when prompted
```

### Deliverable 4 — Test Passwordless SSH
```bash
ssh deployer@ansible01-alejandra
sudo -i
exit
exit
ssh deployer@ansible02-alejandra
sudo -i
exit
exit
```

---

## Part 5 — First Ansible Run

### Set Up Directory Structure and Inventory
```bash
mkdir -p ~/ansible/roles
cd ~/ansible
echo ansible01-alejandra >> inventory.txt
echo ansible02-alejandra >> inventory.txt
cat inventory.txt
```

### Run the Ansible Ping Module
```bash
ansible all -m ping -i inventory.txt
```
Both nodes should return `"ping": "pong"`.

### Deliverable 5 — Ad-hoc Command (not id)
```bash
ansible all -a "free -m" -i inventory.txt
```
This shows memory usage on all managed nodes.

---

## Part 6 — Inventory Groups & Webmin Playbook

### Update Inventory with [webmin] Group
```bash
nano ~/ansible/inventory.txt
```
```
ansible01-alejandra
[webmin]
ansible02-alejandra
```

### Test Ping Against Just the webmin Group
```bash
ansible webmin -m ping -i inventory.txt
```

### Install the Webmin Role from Ansible Galaxy
```bash
ansible-galaxy install semuadmin.webmin -p roles/
```

### Create the Webmin Playbook
```bash
nano roles/webmin.yml
```
```yaml
---
- name: webmin SYS265
  hosts: webmin
  become: true
  vars:
    install_utilities: false
    firewalld_enable: true
  roles:
  - semuadmin.webmin
  tasks:
  - name: add firewall rule
    firewalld:
      port: 10000/tcp
      permanent: true
      state: enabled
```

### Run the Playbook
```bash
ansible-playbook -i inventory.txt roles/webmin.yml
```

**Note:** The playbook reboots ansible02 at the end. Wait 1-2 minutes before trying to access Webmin.

**Problem:** After ansible02 came back up, the Webmin web interface at `https://ansible02-alejandra:10000` was unreachable.

**Fix:** The firewall rule had been added by the playbook but needed a reload after the reboot:
```bash
ssh deployer@ansible02-alejandra
sudo firewall-cmd --reload
```

**Problem:** Could not log into Webmin as root — root account is locked by default on Rocky Linux.

**Fix:** Logged in as `deployer` instead, which has full sudo rights.

### Deliverable 6 — Screenshot of Webmin logged-in interface
Access from mgmt01 browser: `https://ansible02-alejandra:10000`

---

## Part 7 — Ansible Galaxy Role on ansible01 (Deliverable 7 & 8)

### Install geerlingguy.git Role
```bash
ansible-galaxy install geerlingguy.git -p roles/
```

### Update Inventory
```bash
nano ~/ansible/inventory.txt
```
```
[git]
ansible01-alejandra
[webmin]
ansible02-alejandra
```

### Create the Git Playbook
```bash
nano roles/git.yml
```
```yaml
---
- name: git SYS265
  hosts: git
  become: true
  roles:
  - geerlingguy.git
```

### Run the Playbook
```bash
ansible-playbook -i inventory.txt roles/git.yml
```

### Deliverable 8 — Verify git from remote client
```bash
ssh deployer@ansible01-alejandra
git --version
```

---

## Part 8 — Windows Automation

### Verify/Install OpenSSH on mgmt01
OpenSSH was already installed on mgmt01. Verified with:
```powershell
Get-Service sshd
```

### Set PowerShell as Default SSH Shell on mgmt01
```powershell
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true

New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
```

### Deliverable 9 — SSH from controller to mgmt01
```bash
ssh alejandra.jimenez-ad@alejandra.local@mgmt01-alejandra
```

### Update Inventory with Windows Group
```bash
nano ~/ansible/inventory.txt
```
```
[git]
ansible01-alejandra
[webmin]
ansible02-alejandra
[windows]
mgmt01-alejandra
[windows:vars]
ansible_shell_type=powershell
```

### Create ansible.cfg to Disable Host Key Checking
```bash
nano ~/ansible/ansible.cfg
```
```
[defaults]
host_key_checking = false
```

### Deliverable 10 — win_ping against mgmt01
```bash
ansible windows -i inventory.txt -m win_ping -u alejandra.jimenez-ad@alejandra.local --ask-pass
```

---

### Installing OpenSSH on wks01

**Problem:** wks01 was unreachable because OpenSSH was not installed:
```
Get-Service : Cannot find any service with service name 'sshd'.
```

**Fix:** Installed OpenSSH from admin PowerShell on wks01:
```powershell
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType 'Automatic'
```

**Problem:** Installation took extremely long (20+ minutes).

**Fix:** Enabled Windows Update service and used the .msi installer from GitHub instead:
```
https://github.com/PowerShell/Win32-OpenSSH/releases
```

**Problem:** win_ping to wks01 still failed with connection timeout after installation.

**Diagnosis:** The OpenSSH firewall rule was set to **Private** profile only, but the domain network uses the **Domain** profile:
```powershell
Get-NetFirewallRule -Name "OpenSSH*"
# Profile: Private
```

**Fix:**
```powershell
Set-NetFirewallRule -Name "OpenSSH-Server-In-TCP" -Profile Any
```

### Set PowerShell as Default Shell on wks01
```powershell
New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
```

### Update Inventory to Add wks01
```bash
nano ~/ansible/inventory.txt
```
```
[git]
ansible01-alejandra
[webmin]
ansible02-alejandra
[windows]
mgmt01-alejandra
wks01-alejandra
[windows:vars]
ansible_shell_type=powershell
```

### Deliverable 11 — win_ping against both Windows hosts
```bash
ansible windows -i inventory.txt -m win_ping -u alejandra.jimenez-ad@alejandra.local --ask-pass
```
Both mgmt01 and wks01 should return `"ping": "pong"`.

---

## Part 9 — Software Deployment with win_chocolatey

### Create the Windows Software Playbook
```bash
nano roles/windows_software.yml
```
```yaml
---
- name: install windows applications
  hosts: windows
  tasks:
    - name: Install Firefox and 7zip
      win_chocolatey:
        name:
          - firefox
          - 7zip
        state: present
```

### Run the Playbook
```bash
ansible-playbook -i inventory.txt roles/windows_software.yml -u alejandra.jimenez-ad@alejandra.local --ask-pass
```

### Deliverable 12 — Screenshot of successful playbook run

---

### Add Notepad++ to the Playbook (Deliverable 13)

```bash
nano roles/windows_software.yml
```
```yaml
---
- name: install windows applications
  hosts: windows
  tasks:
    - name: Install Firefox, 7zip, and Notepad++
      win_chocolatey:
        name:
          - firefox
          - 7zip
          - notepadplusplus
        state: present
```

```bash
ansible-playbook -i inventory.txt roles/windows_software.yml -u alejandra.jimenez-ad@alejandra.local --ask-pass
```

### Verify Installed Packages from mgmt01
SSH into mgmt01 and run:
```powershell
C:\ProgramData\chocolatey\bin\choco.exe list
```
**Note:** The `--local-only` flag has been removed in newer versions of Chocolatey (v2+). Use `choco list` without any flags.

Confirmed packages installed: firefox, 7zip, chocolatey, notepadplusplus.

### Deliverable 13 — Screenshot of choco list output showing notepadplusplus

---

## Summary of Key Lessons Learned

- **Ubuntu uses Netplan** for network config, not nmcli/NetworkManager like Rocky Linux
- **`users` command** only shows currently logged-in users, not all accounts on the system
- **ssh-agent** must be started with `eval $(ssh-agent)` before running `ssh-add`, and never use `sudo` with `ssh-add`
- **Ansible only needs to be installed on the controller**, not on managed nodes
- **Root is locked by default** on Rocky Linux — use a sudo user to log into Webmin
- **Windows firewall rules** default to Private profile — change to Any for domain environments
- **Chocolatey v2+** removed the `--local-only` flag from `choco list`
- Always use your **domain admin username** (e.g. `alejandra.jimenez-ad@alejandra.local`) when running Ansible against Windows hosts