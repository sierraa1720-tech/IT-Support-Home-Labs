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
| VM Name | WIN11_HELPDESK |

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
