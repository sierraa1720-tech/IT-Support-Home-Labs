# Lab 06 – Active Directory Administration

## Lab Status
Completed

## Overview

This lab demonstrates enterprise Active Directory administration, Windows domain integration, DNS troubleshooting, domain user authentication, password recovery, and organizational unit management within a virtualized IT support environment.

## Scenario

An organization requires a Windows 11 workstation to be integrated into its existing Active Directory domain. The IT Support Technician must establish network connectivity, configure domain DNS resolution, troubleshoot domain controller discovery failures, join the workstation to the domain, and verify successful domain user authentication.

Additionally, a domain user experiences a sign-in failure requiring password recovery and authentication testing.

## Lab Objectives

- Configure workstation network connectivity.
- Establish communication with the domain controller.
- Configure and troubleshoot Active Directory DNS.
- Investigate domain controller discovery failures.
- Join a Windows 11 workstation to an Active Directory domain.
- Verify domain administrator authentication.
- Perform a domain user password reset.
- Verify standard domain user authentication.
- Create a workstation organizational unit.
- Manage Active Directory computer objects.
- Prepare the workstation for Group Policy deployment.

## Lab Environment

| Component | Configuration |
|---|---|
| Virtualization Platform | Oracle VirtualBox |
| Server Operating System | Windows Server 2022 |
| Client Operating System | Windows 11 Pro |
| Domain Controller | SRV-DC01 |
| Domain | sierra.local |
| Domain Controller IP | 192.168.56.10 |
| Workstation | WIN11HELPDESK |
| Workstation IP | 192.168.56.102 |
| Subnet Mask | 255.255.255.0 |
| Network Type | Host-only Network |
| Domain User | Alex Morgan |
| Organizational Unit | Workstations |

## Implementation

### 1. Workstation Network Configuration

- Reviewed the existing Windows 11 network configuration.
- Configured a secondary VirtualBox host-only network adapter.
- Verified the workstation received an IPv4 address on the host-only network.
- Successfully established connectivity with the domain controller.
- Confirmed network communication with zero packet loss.

### 2. Active Directory DNS Configuration

- Configured the workstation to use the domain controller as its DNS server.
- Flushed the local DNS resolver cache.
- Tested domain name resolution.
- Verified Active Directory LDAP SRV records.
- Identified unwanted DNS records associated with the domain controller's NAT interface.

### 3. DNS Troubleshooting and Remediation

- Investigated incorrect domain controller DNS records.
- Removed unwanted NAT-associated DNS records.
- Reviewed network adapter DNS registration settings.
- Restricted DNS server listening interfaces to the host-only IP address.
- Verified corrected DNS records.
- Temporarily disabled the workstation's NAT adapter to isolate domain network communication.

### 4. Domain Controller Discovery Troubleshooting

The workstation initially failed to locate the domain controller and returned the following error:

    ERROR_NO_SUCH_DOMAIN
    Status = 1355 (0x54b)

Further investigation revealed that the workstation's active host-only adapter did not have an effective IPv4 DNS server configured, despite the intended graphical configuration.

PowerShell was used to configure the correct DNS server directly.

After applying the configuration and flushing the DNS cache, domain controller discovery completed successfully.

### 5. Windows 11 Domain Integration

- Accessed Windows System Properties.
- Configured the workstation to join the sierra.local domain.
- Authenticated using authorized domain administrator credentials.
- Successfully joined the Active Directory domain.
- Restarted the workstation.
- Verified domain administrator sign-in and authentication.

### 6. Domain User Password Recovery

A standard domain user, Alex Morgan, experienced an unsuccessful sign-in attempt.

Troubleshooting actions included:

- Accessing Active Directory Users and Computers.
- Locating the affected domain user.
- Resetting the user's password.
- Retesting workstation authentication.
- Confirming successful domain user sign-in.

### 7. Active Directory Workstation Management

- Located the WIN11HELPDESK computer object in the default Computers container.
- Created a dedicated Workstations organizational unit.
- Enabled protection against accidental deletion.
- Moved WIN11HELPDESK into the Workstations OU.
- Prepared the computer object for targeted Group Policy deployment.

### 8. Final Authentication Verification

Performed final workstation authentication and domain connectivity checks using:

- Current user identity verification.
- Logon server verification.
- Domain controller discovery.

Successfully completed the final domain authentication testing.

## Commands and Administrative Tools

### Network Configuration

    ipconfig /all

    ping 192.168.56.10

    ipconfig /flushdns

### DNS Diagnostics

    nslookup sierra.local 192.168.56.10

    nslookup -type=SRV _ldap._tcp.dc._msdcs.sierra.local 192.168.56.10

### PowerShell DNS Configuration

    Get-DnsClientServerAddress -InterfaceAlias "Ethernet 2"

    Set-DnsClientServerAddress -InterfaceAlias "Ethernet 2" -ServerAddresses "192.168.56.10"

### Domain Controller Discovery

    nltest /dsgetdc:sierra.local /force

    nltest /dsgetdc:sierra.local

### Authentication Verification

    whoami

    echo %logonserver%

### Administrative Utilities

| Utility | Purpose |
|---|---|
| ncpa.cpl | Network adapter configuration |
| dnsmgmt.msc | DNS server administration |
| sysdm.cpl | Computer and domain membership configuration |
| dsa.msc | Active Directory Users and Computers |
| PowerShell | DNS configuration and diagnostics |
| Command Prompt | Network and authentication verification |

## Troubleshooting Summary

| Issue | Resolution | Outcome |
|---|---|---|
| Workstation required domain network connectivity | Configured host-only network adapter | Successful connectivity |
| Unwanted domain controller DNS records | Removed unwanted records and restricted DNS listening interfaces | Correct DNS resolution during testing |
| Domain controller discovery error 1355 | Investigated effective DNS configuration | Missing IPv4 DNS configuration identified |
| Workstation DNS configuration not effective | Applied DNS configuration using PowerShell | Successful domain controller discovery |
| Domain user sign-in failure | Reset domain user password | Successful subsequent authentication |
| Workstation required centralized organization | Created Workstations OU and moved computer object | Ready for Group Policy deployment |

## Technical Skills Demonstrated

- Active Directory Domain Services administration
- Windows domain integration
- Enterprise DNS troubleshooting
- Network adapter configuration
- TCP/IP diagnostics
- LDAP SRV record verification
- PowerShell administration
- Domain controller discovery
- Domain user authentication
- Password recovery
- Computer object management
- Organizational unit administration
- Enterprise IT troubleshooting
- Technical documentation

## Environment Notes

The workstation's NAT adapter was disabled during troubleshooting to isolate domain network communication. Internet connectivity through that adapter remains unavailable while it is disabled.

Unwanted DNS records were removed and corrected DNS resolution was verified during testing. Long-term prevention of unwanted record registration was not independently established.

The precise cause of the initial domain user sign-in failure was not independently established; successful authentication was confirmed following the password reset.

## Lab Summary

Successfully integrated a Windows 11 Pro workstation into the sierra.local Active Directory domain.

Resolved domain controller discovery failures through structured network diagnostics, DNS record investigation, and PowerShell-based DNS configuration.

Demonstrated domain administrator authentication, standard domain user authentication, password recovery, and centralized workstation management.

The workstation was successfully organized into a dedicated Workstations organizational unit, establishing the foundation for Group Policy configuration in Lab 07.

## Screenshot Evidence

### Phase 1 – Initial Network Assessment

#### 01 – Workstation Before Domain Join
![Workstation Before Domain Join](01-windows11-workstation-before-domain-join.png)

#### 02 – Initial Network Configuration
![Initial Network Configuration](02-windows11-workstation-network-configuration.png)

#### 03 – Dual Network Adapter Verification
![Dual Network Adapter Verification](03-windows11-dual-network-adapter-verification.png)

#### 04 – Domain Controller Connectivity Test
![Domain Controller Ping](04-windows11-to-domain-controller-ping.png)

### Phase 2 – DNS Investigation

#### 05 – Domain DNS Configuration
![Domain DNS Configuration](05-windows11-domain-dns-configuration.png)

#### 06 – Domain DNS Resolution
![Domain DNS Resolution](06-windows11-domain-dns-resolution.png)

#### 07 – Active Directory SRV Record Verification
![SRV Record Verification](07-windows11-active-directory-srv-record-verification.png)

#### 08 – Unwanted Domain Controller DNS Records
![Unwanted DNS Records](08-domain-controller-unwanted-dns-records.png)

### Phase 3 – DNS Remediation

#### 09 – Domain Controller DNS Record Cleanup
![DNS Record Cleanup](09-domain-controller-dns-record-cleanup.png)

#### 10 – Original DNS Server Listening Interfaces
![Original DNS Listening Interfaces](10-dns-server-all-listening-interfaces.png)

#### 11 – Restricted DNS Server Listening Interface
![Restricted DNS Listening Interface](11-dns-server-restricted-listening-interface.png)

#### 12 – DNS Verification After Cleanup
![DNS Verification After Cleanup](12-windows11-dns-verification-after-cleanup.png)

### Phase 4 – Domain Controller Discovery Troubleshooting

#### 13 – Domain Controller Discovery Failure
![Domain Controller Discovery Failure](13-windows11-domain-controller-discovery-failure.png)

#### 14 – NAT Adapter Isolation
![NAT Adapter Disabled](14-windows11-nat-adapter-disabled.png)

#### 15 – Active DNS Configuration Investigation
![Active DNS Configuration](15-windows11-active-dns-configuration.png)

#### 16 – PowerShell DNS Client Diagnostics
![DNS Client Diagnostics](16-windows11-dns-client-configuration-diagnostics.png)

### Phase 5 – Successful Troubleshooting Resolution

#### 17 – PowerShell DNS Configuration and Remediation
![PowerShell DNS Configuration](17-windows11-powershell-dns-configuration.png)

#### 18 – Successful Domain Controller Discovery
![Domain Controller Discovery Success](18-windows11-domain-controller-discovery-success.png)

### Phase 6 – Windows 11 Domain Integration

#### 19 – Domain Join Configuration
![Domain Join Configuration](19-windows11-domain-join-configuration.png)

#### 20 – Successful Active Directory Domain Join
![Successful Domain Join](20-windows11-successful-domain-join.png)

#### 21 – Windows 11 Domain Sign-In Screen
![Domain Sign-In Screen](21-windows11-domain-sign-in-screen.png)

### Phase 7 – Domain User Authentication

#### 22 – Successful Domain Administrator Sign-In
![Domain Administrator Sign-In](22-windows11-domain-sign-in-success.png)

#### 23 – Domain Administrator Authentication Verification
![Domain Administrator Authentication](23-windows11-domain-authentication-verification.png)

#### 24 – Successful Standard Domain User Sign-In
![Standard Domain User Sign-In](24-windows11-standard-domain-user-sign-in.png)

### Phase 8 – Active Directory Workstation Management

#### 25 – Domain-Joined Workstation
![Domain-Joined Workstation](25-active-directory-domain-joined-workstation.png)

#### 26 – Workstations Organizational Unit Creation
![Workstations OU Creation](26-active-directory-workstations-ou-creation.png)

#### 27 – Workstation Organizational Unit Assignment
![Workstation OU Assignment](27-active-directory-workstation-ou-assignment.png)

### Phase 9 – Final Authentication and Resolution Verification

#### 28 – Final Domain Authentication Verification
![Final Domain Authentication Verification](28-windows11-final-domain-authentication-verification.png)

## Disclaimer

This lab was conducted in a controlled virtualized environment for educational and professional development purposes. All accounts, systems, and troubleshooting scenarios were simulated.
