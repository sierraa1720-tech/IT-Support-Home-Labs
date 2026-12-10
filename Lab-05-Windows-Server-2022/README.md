# Lab 5 — Windows Server 2022 Deployment and Configuration

## Lab Overview

This lab documents the deployment and configuration of Windows Server 2022 using Oracle VirtualBox. The server was promoted to an Active Directory Domain Services (AD DS) domain controller for the `sierra.local` domain.

## Environment

| Component | Configuration |
|---|---|
| Virtualization | Oracle VirtualBox |
| Operating System | Windows Server 2022 Standard Evaluation |
| Server Name | SRV-DC01 |
| Domain | sierra.local |
| Static IPv4 | 192.168.56.10 |
| Subnet Mask | 255.255.255.0 |
| DNS Server | 127.0.0.1 |

## Objectives Completed

- Installed Windows Server 2022.
- Configured two virtual network adapters.
- Configured a static IP address.
- Installed Active Directory Domain Services.
- Promoted the server to a domain controller.
- Created the `sierra.local` forest.
- Configured and verified DNS.
- Created a Helpdesk organizational unit.
- Created domain user Alex Morgan.
- Created Helpdesk-Staff security group.
- Added Alex Morgan to Helpdesk-Staff.
- Practiced enabling, disabling, and resetting user accounts.
- Verified DNS and LDAP service records.
- Performed domain controller health diagnostics.

## Network Configuration

The server uses two network adapters:

**Adapter 1 — NAT**
- Dynamic IPv4 configuration.
- DNS registration disabled to prevent registration of the NAT address.

**Adapter 2 — Host-only**
- Static IPv4: `192.168.56.10`
- Subnet Mask: `255.255.255.0`
- DNS Server: `127.0.0.1`
- DNS registration enabled.

## Active Directory Configuration

- Domain: `sierra.local`
- Domain Controller: `SRV-DC01`
- Organizational Unit: `Helpdesk`
- Domain User: Alex Morgan
- Security Group: Helpdesk-Staff

Account management included creating users, enabling and disabling accounts, resetting passwords, and managing group membership.

## DNS Verification

The following commands were used:

```cmd
nslookup -type=A sierra.local 192.168.56.10
nslookup -type=A srv-dc01.sierra.local 192.168.56.10
```

Both records successfully resolved to `192.168.56.10`.

LDAP service discovery was verified using:

```cmd
nslookup -type=SRV _ldap._tcp.dc._msdcs.sierra.local 192.168.56.10
```

The lookup successfully returned the domain controller and LDAP service information.

## Domain Controller Health Checks

| Test | Result |
|---|---|
| DNS Diagnostic | Passed with Basic DNS warning |
| Advertising | Passed |
| Services | Passed |
| Final `dcdiag /q` | No reported errors |

The DNS diagnostic identified a dynamic IP address on the NAT adapter. DNS registration was subsequently disabled on that adapter while remaining enabled on the static host-only adapter.

## Troubleshooting

### DNS and Multiple Network Adapters

The server initially had a dynamic NAT address and a static host-only address.

The adapters were reviewed separately to ensure the domain controller registered its static address in DNS.

Commands used:

```cmd
ipconfig /flushdns
ipconfig /registerdns
```

### DNS Resolution

Forward DNS lookups were performed against the host-only DNS address. Both the domain and domain controller hostname resolved successfully.

### Domain Controller Diagnostics

The `dcdiag` utility was used to verify DNS, Advertising, and Services functionality.

The final quiet diagnostic returned no reported errors.

## Screenshot Evidence

The following screenshots document the complete Windows Server 2022 deployment, Active Directory configuration, DNS troubleshooting, and domain controller verification process.

### 1. Windows Server 2022 Installation and Setup

![01 - VM Configuration](./01-windows-server-2022-vm-configuration.png)

![02 - Hardware Configuration](./02-windows-server-2022-hardware-configuration.png)

![03 - Virtual Disk Configuration](./03-windows-server-2022-virtual-disk-configuration.png)

![04 - Installation Screen](./04-windows-server-2022-installation-screen.png)

![05 - Installation Start](./05-windows-server-2022-installation-start.png)

![06 - Edition Selection](./06-windows-server-2022-edition-selection.png)

![08 - Windows Server Desktop](./08-windows-server-2022-desktop.png)

![09 - Hostname Verification](./09-windows-server-hostname-verification.png)

### 2. Network Configuration

![10 - Network Baseline](./10-windows-server-network-baseline.png)

![11 - Dual Network Adapters](./11-windows-server-dual-network-adapters.png)

![12 - Static IP Configuration](./12-windows-server-static-ip-configuration.png)

![13 - Static IP Verification](./13-windows-server-static-ip-verification.png)

### 3. Active Directory Domain Services Installation

![14 - Server Role Installation Target](./14-server-role-installation-target.png)

![15 - Active Directory Domain Services Installation](./15-active-directory-domain-services-installation.png)

![15 - Active Directory Domain Services Role](./15-active-directory-domain-services-role.png)

![16 - AD DS Promotion Notification](./16-ad-ds-promotion-notification.png)

![17 - New Forest Configuration](./17-active-directory-new-forest-configuration.png)

![18 - Domain Controller Options](./18-domain-controller-options.png)

![19 - DNS Options](./19-active-directory-dns-options.png)

![20 - NetBIOS Domain Configuration](./20-active-directory-netbios-domain.png)

![21 - Database Paths](./21-active-directory-database-paths.png)

![23 - Prerequisites Check](./23-active-directory-prerequisites-check.png)

![24 - Domain Administrator Authentication](./24-domain-administrator-authentication.png)

![24 - First Domain Controller Sign-in](./24-domain-controller-first-sign-in.png)

### 4. Active Directory User and Group Management

![25 - Active Directory Users and Computers](./25-active-directory-users-and-computers.png)

![26 - Helpdesk Organizational Unit](./26-active-directory-helpdesk-ou.png)

![27 - Domain User Creation](./27-active-directory-user-creation.png)

![28 - User Password Configuration](./28-active-directory-user-password.png)

![29 - Created Domain User](./29-active-directory-created-user.png)

![30 - Disable User Account](./30-active-directory-disable-user.png)

![31 - Enable User Account](./31-active-directory-enable-user.png)

![32 - Password Reset](./32-active-directory-password-reset.png)

![33 - Security Group Creation](./33-active-directory-security-group.png)

![34 - Group Membership](./34-active-directory-group-membership.png)

### 5. DNS Configuration and Troubleshooting

![36 - Active Directory DNS Resolution](./36-active-directory-dns-resolution.png)

![36 - Initial DNS Resolution Test](./36-dns-resolution-initial-test.png)

![37 - NAT DNS Registration Disabled](./37-nat-dns-registration-disabled.png)

![39 - DNS Manager Forward Lookup Zone](./39-dns-manager-forward-lookup-zone.png)

![40 - Sierra Domain DNS Records](./40-sierra-domain-dns-records.png)

![41 - NAT DNS Record Cleanup](./41-dns-nat-record-cleanup.png)

![42 - DNS Resolution After Cleanup](./42-dns-resolution-after-cleanup.png)

![43 - Active Directory SRV Record Verification](./43-active-directory-srv-record-verification.png)

![44 - Domain Controller Health Diagnostics](./44-domain-controller-health-diagnostics.png)

### 6. Final DNS and Domain Controller Verification

![45 - DNS Health Test](./45-domain-controller-dns-health-test.png)

![46 - NAT Adapter DNS Registration](./46-nat-adapter-dns-registration.png)

![47 - Host-Only DNS Registration](./47-host-only-dns-registration.png)

![48 - Final DNS Record Verification](./48-dns-final-record-verification.png)

![49a - Domain Controller Advertising Test](./49a-domain-controller-advertising.png)

![49b - Domain Controller Services Test](./49b-domain-controller-services.png)

![50 - Final Domain Controller Diagnostics](./50-domain-controller-final-diagnostics.png)

## Lab Status

Completed — all available screenshot evidence uploaded and documented.


## Lab Status

Completed — all available screenshot evidence uploaded and documented.



## Summary

Successfully deployed Windows Server 2022 as an Active Directory domain controller for `sierra.local`.

Configured networking, static IP addressing, DNS, Active Directory users, organizational units, and security groups.

Verified DNS resolution, LDAP service discovery, domain controller advertising, and essential services.

The final domain controller diagnostic returned no reported errors.

## Lab Status

Completed — screenshot evidence pending upload to GitHub.

