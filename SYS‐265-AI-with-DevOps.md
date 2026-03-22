## Overview

In this lab, Ansible was used to automate system administration tasks, system hardening tasks, and Windows GPO-style security configurations across multiple Linux and Windows machines. The environment consisted of a Linux Ansible controller, two Rocky Linux servers, and three Windows domain-joined machines. The goal was to generate a large Ansible playbook, select specific elements from it, execute the playbook, and verify that each selected element was successfully applied.

---

## Environment

### Machines Used

| Hostname | Role |
|---|---|
| `controller-alejandra` | Ubuntu Ansible Controller |
| `ansible01-alejandra` | Rocky Linux |
| `ansible02-alejandra` | Rocky Linux |
| `ad01-alejandra` | Windows Server Core Domain Controller |
| `mgmt01-alejandra` | Windows Server GUI |
| `wks01-alejandra` | Windows 11 Client |

### Inventory File

The inventory file was configured to group Linux and Windows hosts and define connection settings for SSH and WinRM.

**`inventory.ini`**
```ini
[controller]
controller-alejandra ansible_connection=local

[windows]
ad01-alejandra
mgmt01-alejandra
wks01-alejandra

[rocky]
ansible01-alejandra
ansible02-alejandra

[windows:vars]
ansible_user=alejandra.jimenez-ad
ansible_password=PASSWORD
ansible_connection=winrm
ansible_port=5985
ansible_winrm_transport=ntlm
ansible_winrm_server_cert_validation=ignore

[rocky:vars]
ansible_user=alejandra
ansible_password=PASSWORD
ansible_become=true
ansible_become_password=PASSWORD
```

---

## Selected Playbook Elements

| Category | Group | Element |
|---|---|---|
| System Administration | Group 05 | Linux backup folder |
| System Administration | Group 05 | Export Windows service list |
| System Hardening | Group 02 | Enable firewalld |
| System Hardening | Group 05 | SSH MaxAuthTries |
| GPO Hardening | Group 03 | Legal notice |
| GPO Hardening | Group 04 | Disable Registry Tools |

---

## Step-by-Step Process

### Step 1 — Test Linux Connectivity
```bash
ansible rocky -i inventory.ini -m ping
```

Tested SSH connectivity from the controller to the Rocky Linux servers.

---

### Step 2 — Configure WinRM on Windows Hosts

On each Windows machine, PowerShell was used to enable WinRM and allow remote management.
```powershell
winrm quickconfig
Enable-PSRemoting -Force
Set-Service WinRM -StartupType Automatic
Start-Service WinRM
winrm set winrm/config/service/auth '@{Basic="true"}'
winrm set winrm/config/service '@{AllowUnencrypted="true"}'
Get-NetFirewallRule | Where-Object {$_.DisplayName -like "*WinRM*"} | Enable-NetFirewallRule
winrm enumerate winrm/config/listener
```

---

### Step 3 — Test Windows Connectivity
```bash
ansible windows -i inventory.ini -m ansible.windows.win_ping
```

Tested WinRM connectivity from the controller to the Windows machines.

---

### Step 4 — Check Playbook Syntax
```bash
ansible-playbook -i inventory.ini biglab.yml --syntax-check
```

Verified that the playbook YAML syntax was valid before execution.

---

### Step 5 — Dry Run Playbook
```bash
ansible-playbook -i inventory.ini biglab.yml --check
```

Simulated playbook execution without making changes.

---

### Step 6 — Run Playbook
```bash
ansible-playbook -i inventory.ini biglab.yml
```

Executed the playbook and applied all selected configurations to the target systems.

---

## Verification

### Element 1 — Linux Backup Folder
```bash
ls -ld /opt/config_backups
```

Confirmed the Linux backup directory was created successfully.

---

### Element 2 — Windows Service Export
```powershell
dir C:\ConfigBackups
```

Confirmed the Windows service list was exported to a text file.

---

### Element 3 — Enable firewalld
```bash
systemctl status firewalld
```

Confirmed that firewalld was installed, enabled, and running.

---

### Element 4 — SSH MaxAuthTries
```bash
grep '^MaxAuthTries' /etc/ssh/sshd_config
```

Confirmed that SSH login attempts were limited for security hardening.

---

### Element 5 — Legal Notice
```powershell
Get-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" | Select-Object legalnoticecaption, legalnoticetext
```

Verified that the Windows legal notice was configured through the registry.

---

### Element 6 — Disable Registry Tools
```powershell
reg query "HKCU\Software\Microsoft\Windows\CurrentVersion\Policies\System" /v DisableRegistryTools
```

Produced an error stating registry editing was disabled — confirming the policy was successfully applied.

---

## Problems Encountered & Solutions

### Problem 1 — Host Pattern Could Not Be Matched

**Error:**
```
Could not match supplied host pattern, ignoring: Controller
```

**Solution:**  
The playbook used incorrect hostnames. The playbook and inventory file were updated to use the correct hostnames with the `-alejandra` suffix.

---

### Problem 2 — SSH Permission Denied for Rocky Hosts

**Error:**
```
Permission denied (publickey,password)
```

**Solution:**  
The correct username and password were added to the inventory file under `[rocky:vars]`, and SSH host keys were accepted manually:
```bash
ssh alejandra@ansible01-alejandra
ssh alejandra@ansible02-alejandra
```

---

### Problem 3 — Missing sudo Password

**Error:**
```
Missing sudo password
```

**Solution:**  
Added the following to `inventory.ini`:
```ini
ansible_become=true
ansible_become_password=PASSWORD
```

---

### Problem 4 — Windows WinRM Timeout

**Error:**
```
Connection timed out port 5986 /wsman
```

**Solution:**  
WinRM was enabled on Windows machines and the inventory file was updated to use port `5985` instead of `5986`.

---

### Problem 5 — WinRM Authentication Failed

**Error:**
```
The specified credentials were rejected by the server
```

**Solution:**  
The correct domain user account was specified:
```ini
ansible_user=alejandra.jimenez-ad
```

---

### Problem 6 — Registry Query Blocked

**Error:**
```
Registry editing has been disabled by your administrator
```

**Solution:**  
This confirmed the Disable Registry Tools policy was successfully applied. PowerShell was used instead to verify the legal notice registry values.

---

## Conclusion

This lab demonstrated how Ansible can automate administrative tasks, apply security hardening configurations, and configure Windows registry settings similar to GPO policies — without using the Group Policy Management Console. Multiple connectivity and authentication issues were encountered, including SSH authentication, WinRM configuration, and credential authentication. Each issue was resolved through inventory configuration changes, enabling WinRM services, and adjusting authentication methods. After troubleshooting, the playbook executed successfully and all selected elements were verified on the target systems.