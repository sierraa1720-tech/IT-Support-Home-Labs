# 01 — Windows 11 Virtual Machine Setup

## Overview

This section documents the setup and preparation of a Windows 11 Pro virtual machine using Oracle VirtualBox.

The purpose was to establish a working virtual environment for hands-on Tier 1 Help Desk troubleshooting and Windows administration exercises.

## Lab Environment

| Component | Configuration |
|---|---|
| Host Computer | Dell Latitude 5420 |
| Processor | Intel Core i5-1145G7 |
| Host Memory | 16 GB RAM |
| Host Storage | 512 GB SSD |
| Virtualization Software | Oracle VirtualBox |
| Guest Operating System | Windows 11 Pro |
| VM Name | Windows 11 Help Desk Lab |

## Setup Activities

- Created and configured a Windows 11 virtual machine.
- Selected the Windows 11 installation ISO.
- Configured virtual hardware resources.
- Installed Windows 11 Pro.
- Installed and verified VirtualBox Guest Additions.
- Checked Windows Update.
- Created a clean baseline snapshot.
- Investigated UEFI boot configuration issues.

## Troubleshooting Experience

During virtual machine setup, I encountered boot-related issues involving the UEFI Boot Manager and a CD-ROM boot warning.

I worked through the boot configuration and installation process to establish a functioning Windows 11 environment.

The virtual machine was subsequently configured and prepared for performance diagnostics.

## Troubleshooting: Black Screen and UEFI Boot Issues

During the initial Windows 11 virtual machine setup, I encountered a black screen during startup and difficulties progressing through the UEFI boot process.

### Issue 1: Virtual Machine Black Screen

**Problem:**

The virtual machine displayed a black screen during startup.

**Troubleshooting performed:**

- Adjusted the virtual machine CPU allocation.
- Applied an additional VirtualBox configuration adjustment.

**Configuration command used:**

```powershell
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" setextradata "Windows 11 Help Desk Lab" "VBoxInternal/EM/ExitOptimizationEnabled" 0
```

This adjustment was used during troubleshooting to address the startup display issue.

### Issue 2: UEFI Boot Manager

**Problem:**

The virtual machine encountered difficulties booting from the Windows 11 installation media.

**Troubleshooting performed:**

1. Restarted the virtual machine.
2. Accessed the UEFI Boot Manager.
3. Selected the UEFI VBOX CD-ROM boot option.
4. Continued through the Windows 11 installation process.

### Resolution

The virtual machine successfully proceeded through Windows 11 Pro installation and initial configuration.

These troubleshooting steps helped establish a functioning virtual environment for subsequent Windows administration and performance diagnostics.

### Skills Demonstrated

- VirtualBox troubleshooting
- UEFI boot configuration
- Virtual processor configuration
- Command-line configuration
- Windows 11 installation troubleshooting
- Technical problem-solving

## Screenshot Evidence

The following screenshots document the setup process:

1. [Windows System Specifications](01-windows-system-specifications.png)
2. [Guest Additions Installation](02-guest-additions-installation.png)
3. [Guest Additions Completed](03-guest-additions-completed.png)
4. [Guest Additions Verification](04-guest-additions-verification.png)
5. [Windows Update Verification](05-windows-update-verification.png)
6. [Clean Baseline Snapshot](06-clean-baseline-snapshot.png)
7. [UEFI CD-ROM Boot Warning](07-uefi-cdrom-boot-warning.png)

## Skills Demonstrated

- Virtual machine configuration
- Windows 11 Pro installation
- VirtualBox administration
- UEFI boot troubleshooting
- Guest Additions installation
- Windows Update verification
- Virtual machine preparation
- Technical documentation

---

*This virtual environment was prepared for independent IT Support home lab exercises.*
