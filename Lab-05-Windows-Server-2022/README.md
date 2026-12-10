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

| Filename | Description |
|---|---|
| 45-domain-controller-dns-health-test | DNS health diagnostic |
| 46-nat-adapter-dns-registration | NAT DNS registration setting |
| 47-host-only-dns-registration | Host-only DNS registration setting |
| 48-dns-final-record-verification | Forward DNS lookup verification |
| 49a-domain-controller-advertising | Advertising test |
| 49b-domain-controller-services | Services test |
| 50-domain-controller-final-diagnostics | Final DCDIAG verification |

## Summary

Successfully deployed Windows Server 2022 as an Active Directory domain controller for `sierra.local`.

Configured networking, static IP addressing, DNS, Active Directory users, organizational units, and security groups.

Verified DNS resolution, LDAP service discovery, domain controller advertising, and essential services.

The final domain controller diagnostic returned no reported errors.

## Lab Status

Completed — screenshot evidence pending upload to GitHub.

