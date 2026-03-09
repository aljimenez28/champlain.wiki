## Overview

This lab focused on deploying software across an Active Directory domain using Group Policy. The main objective was to configure a Group Policy Object that installs PuTTY on a workstation automatically during startup. The deployment used an MSI package stored on a shared network folder.

The lab also required verifying the deployment using Windows Event Viewer and PowerShell event log queries.

---

## Lab Environment

| Component | Value |
|---|---|
| Domain Controller | AD01 |
| Management Server | MGMT01 |
| Client Workstation | WKS01 |
| Domain | `alejandra.local` |
| Software Deployed | PuTTY 64-bit MSI installer |

---

## Step 1: Creating Organizational Units

First, the environment was prepared by creating and organizing the required OUs.

### Actions

Using Active Directory Users and Computers, a new OU named **Test OU** was created.

After that, PowerShell was used to create a new OU for the deployment:
```powershell
New-ADOrganizationalUnit -Name "Software Deploy" -Path "DC=alejandra,DC=local"
```

The workstation and domain user account were then moved into the new OU:
```powershell
Get-ADComputer WKS01 | Move-ADObject -TargetPath "OU=Software Deploy,DC=alejandra,DC=local"
Get-ADUser alejandra.jimenez-lo | Move-ADObject -TargetPath "OU=Software Deploy,DC=alejandra,DC=local"
```

The Test OU was then deleted:
```powershell
Remove-ADOrganizationalUnit -Identity "OU=Test OU,DC=alejandra,DC=local"
```

---

## Step 2: Preparing the Software Share

A shared folder was required so domain computers could access the installation package.

**Creating the folder** on MGMT01:
```
C:\Software
```

**Creating the SMB Share** using PowerShell:
```powershell
New-SmbShare -Name Software -Path C:\Software -ReadAccess "Domain Users"
```

**Verification:**
```powershell
Get-SmbShare Software
```

---

## Step 3: Downloading the PuTTY Installer

> ⚠️ **Issue:** Initially, the wrong version of PuTTY was downloaded.

The portable ZIP version was mistakenly downloaded, which contains only `.exe` files:
```
putty.exe
plink.exe
pscp.exe
```

This version **cannot** be deployed through Group Policy — GPO software deployment requires an **MSI installer package**.

### Solution

The correct installer was downloaded:
```
putty-64bit-0.83-installer.msi
```

The installer was placed inside `C:\Software`.

---

## Step 4: Verifying the Network Share

The share was tested from WKS01 using the network path:
```
\\mgmt01-alejandra\Software
```

> ⚠️ **Issue:** The `.msi` file did not appear in the network folder even though it existed locally.

### Troubleshooting

Commands used to verify contents:
```cmd
dir C:\Software
```

The file existed locally but did not appear in the share.

### Solution

The file was renamed to force a refresh:
```
putty-64bit-0.83-installer (1).msi  →  putty.msi
```

After refreshing the network view, the file appeared correctly.

---

## Step 5: Creating the Group Policy Object

Using Group Policy Management, a new GPO was created and linked to the **Software Deploy** OU.

- **GPO Name:** `Deploy SW`

---

## Step 6: Configuring Software Installation

Inside the GPO editor, navigated to:
```
Computer Configuration > Policies > Software Settings > Software Installation
```

A new package was added.

> ⚠️ **Important:** The MSI must be selected using the **network UNC path**, not a local path.

**Correct path used:**
```
\\mgmt01-alejandra\Software\putty.msi
```

**Deployment method:** `Assigned`

---

## Step 7: Forcing Group Policy Update

On WKS01, the policy update command was run:
```cmd
gpupdate /force
```

The workstation was restarted so the software installation policy could apply.

---

## Deliverable 3 Issue: Software Installation Failure

Despite correct configuration, the installation repeatedly failed.

### Error (Event Viewer)
```
Event ID: 108
Source: Application Management Group Policy

Failed to apply changes to software installation settings.
Software changes could not be applied.
Error: %%1612
```

This error indicates that the system cannot access the installation package during policy processing.

### Troubleshooting Steps

**1. Verified network share path**

Confirmed the GPO package source: `\\mgmt01-alejandra\Software\putty.msi`

**2. Verified share configuration**
```powershell
Get-SmbShare Software
# Confirmed path: C:\Software
```

**3. Verified share permissions**
```powershell
Get-SmbShareAccess -Name Software
# Result: Domain Users — Read access
```

**4. Verified installer accessibility**

On WKS01, the installer was manually opened from the network path:
```
\\mgmt01-alejandra\Software\putty.msi
```

The installer launched successfully, confirming:
- ✅ Network access worked
- ✅ Permissions were correct
- ✅ The file was not corrupted

**5. Multiple Group Policy updates**

`gpupdate /force` was executed multiple times and the workstation was restarted several times — the error continued.

**6. Verified GPO package configuration**

Inside the Group Policy editor, the package source and deployment method (`Assigned`) were re-confirmed.

### Final Result

Despite the configuration appearing correct and the installer being accessible from the workstation, Group Policy software installation continued to fail with **Event ID 108 / Error 1612**.

All required lab steps were successfully completed:

- ✅ OU creation and management using PowerShell
- ✅ Network share creation
- ✅ Software deployment configuration via GPO
- ✅ Verification and troubleshooting using Event Viewer and PowerShell

---

## Key Takeaways

### Group Policy Software Deployment
Software can be automatically installed on domain computers through Group Policy using MSI packages.

### UNC Paths Are Required
GPO deployments must reference software using network paths — local paths will not work:
```
\\server\share\file.msi
```

### Event Viewer Is Critical for Troubleshooting
Event logs provide essential diagnostic information when Group Policy operations fail.

### Permissions Matter
Both share permissions and NTFS permissions can affect whether domain computers can access deployment packages.

---

## Conclusion

This lab provided hands-on experience with enterprise software deployment through Active Directory. Although the final deployment verification failed due to a persistent policy processing error, the lab demonstrated the correct configuration process and several troubleshooting methods used by system administrators when diagnosing Group Policy deployment issues.