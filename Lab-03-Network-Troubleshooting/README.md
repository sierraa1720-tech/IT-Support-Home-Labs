
# Lab 3 — Windows Network Troubleshooting

## 1. Lab Overview

This hands-on lab focuses on diagnosing and resolving common Windows 11 network connectivity issues using graphical administration tools and command-line utilities.

The objective is to develop practical networking and troubleshooting skills commonly required in Tier 1 Help Desk and IT Support roles.

## 2. Simulated Help Desk Scenario

**Ticket ID:** HD-004  
**Department:** Human Resources  
**Priority:** Medium  
**Status:** Resolved  

### Reported Issue

An employee reports that their Windows workstation cannot access internet resources. The employee is unable to browse websites and requires assistance restoring network connectivity.

### Technician Assignment

- Investigate the workstation's network configuration.
- Verify the IP address, subnet mask, and default gateway.
- Inspect DHCP and DNS configuration.
- Perform network connectivity tests.
- Identify potential causes of connectivity failure.
- Implement appropriate corrective actions.
- Verify restored network connectivity.
- Document troubleshooting steps and resolution.

## 3. Lab Environment

| Component | Configuration |
|---|---|
| Host Computer | Dell Latitude 5420 |
| Virtualization Software | Oracle VirtualBox |
| Guest Operating System | Windows 11 Pro |
| Windows Computer Name | WIN11HELPDESK |
| Virtual Memory | 6 GB |
| Virtual Processors | 2 |
| Virtual Disk | 80 GB |
| Network Mode | NAT |
| Network Adapter | Intel PRO/1000 MT Desktop |
| IPv4 Address | 10.0.2.15 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 10.0.2.2 |
| DHCP Server | 10.0.2.2 |
| Primary IPv4 DNS Server | 75.75.75.75 |
| Secondary IPv4 DNS Server | 75.75.76.76 |

## 4. Diagnostic Tools and Commands

| Tool or Command | Purpose |
|---|---|
| Command Prompt | Execute network diagnostic commands |
| Windows Network Settings | Inspect and modify network configuration |
| VirtualBox Network Settings | Manage virtual network connectivity |
| ipconfig /all | Display detailed TCP/IP configuration |
| ping | Test network reachability |
| nslookup | Investigate DNS name resolution |
| tracert | Analyze the network path to a destination |
| ncpa.cpl | Access network adapter settings |
| ipconfig /flushdns | Clear the DNS resolver cache |
| ipconfig /release | Release the DHCP-assigned IPv4 address |
| ipconfig /renew | Request an IPv4 address from DHCP |
| Microsoft Edge | Verify end-user internet functionality |

## 5. Initial Network Diagnostics

### 5.1 Virtual Network Adapter Verification

The VirtualBox network configuration was inspected to confirm that the virtual network adapter was enabled and correctly configured.

Verified settings:

- Network Adapter 1 enabled.
- Network mode configured as NAT.
- Intel PRO/1000 MT Desktop network adapter selected.
- Virtual network cable connected.

### 5.2 TCP/IP Configuration Analysis

The following command was executed:

```cmd
ipconfig /all
```

The workstation successfully obtained its IPv4 configuration through DHCP.

| Configuration | Initial Result |
|---|---|
| DHCP Enabled | Yes |
| IPv4 Address | 10.0.2.15 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 10.0.2.2 |
| DHCP Server | 10.0.2.2 |
| Primary IPv4 DNS | 75.75.75.75 |
| Secondary IPv4 DNS | 75.75.76.76 |

### 5.3 Default Gateway Connectivity Test

```cmd
ping 10.0.2.2
```

This command was used to investigate connectivity between the workstation and its default gateway.

### 5.4 External Network Connectivity Test

```cmd
ping 8.8.8.8
```

Results:

| Metric | Result |
|---|---|
| Packets Sent | 4 |
| Packets Received | 4 |
| Packet Loss | 0% |
| Minimum Response Time | 15 ms |
| Maximum Response Time | 16 ms |
| Average Response Time | 15 ms |

The results established a successful baseline for external IPv4 connectivity.

### 5.5 DNS Name Resolution Test

```cmd
nslookup google.com
```

The DNS server successfully returned IPv4 and IPv6 addresses associated with google.com.

This established that DNS name resolution was functioning before fault simulation.

### 5.6 Network Route Analysis

```cmd
tracert -d 8.8.8.8
```

The traceroute identified the default gateway as the first hop and successfully reached the destination at hop 18.

Several intermediate hops returned request timeouts. However, the destination remained reachable.

Intermediate traceroute timeouts do not necessarily indicate a network failure because routers may restrict or deprioritize ICMP responses.

## 6. Incident 1 — Simulated Network Cable Disconnection

### Reported Issue

The workstation experiences a loss of IPv4 network connectivity.

### Fault Simulation

The virtual network cable was disconnected through the VirtualBox network adapter controls.

### Troubleshooting Procedure

The following commands were executed to investigate the connectivity failure:

```cmd
ipconfig /all
ping 8.8.8.8
```

The network adapter configuration and external connectivity were examined following the simulated disconnection.

### Corrective Action

The virtual network cable was reconnected through VirtualBox.

The following commands were executed to verify recovery:

```cmd
ipconfig /all
ping 8.8.8.8
```

### Post-Resolution Results

| Metric | Result |
|---|---|
| IPv4 Address | 10.0.2.15 |
| Default Gateway | 10.0.2.2 |
| Packets Sent | 4 |
| Packets Received | 4 |
| Packet Loss | 0% |
| Minimum Response Time | 13 ms |
| Maximum Response Time | 23 ms |
| Average Response Time | 19 ms |

### Resolution

Reconnecting the virtual network cable restored the workstation's IPv4 configuration and external network connectivity.

**Incident Status:** Resolved

## 7. Incident 2 — Incorrect DNS Server Configuration

### Reported Issue

The workstation retains external IP connectivity but encounters a DNS name resolution failure when querying an incorrectly configured DNS server.

### Fault Simulation

The Windows Network Connections interface was opened using:

```cmd
ncpa.cpl
```

The Ethernet adapter's Internet Protocol Version 4 (TCP/IPv4) properties were accessed.

The original automatic DNS configuration was replaced with the following test address:

```text
192.0.2.1
```

The IPv4 address configuration remained automatic.

### Troubleshooting Procedure

The following command verified the modified DNS configuration:

```cmd
ipconfig /all
```

External IPv4 connectivity was tested:

```cmd
ping 8.8.8.8
```

| Metric | Result |
|---|---|
| Packets Sent | 4 |
| Packets Received | 4 |
| Packet Loss | 0% |
| Minimum Response Time | 12 ms |
| Maximum Response Time | 21 ms |
| Average Response Time | 17 ms |

A DNS query was then directed specifically to the incorrectly configured DNS server:

```cmd
nslookup google.com 192.0.2.1
```

The DNS query returned repeated request timeouts.

### Root Cause

The manually configured IPv4 DNS server was unable to resolve the requested domain name.

Successful external IP connectivity demonstrated that the workstation retained IPv4 network access despite the DNS query failure.

The IPv6 DNS configuration remained unchanged. Therefore, this exercise demonstrated a specific IPv4 DNS server failure rather than a complete system-wide DNS outage.

### Corrective Action

The Ethernet adapter's IPv4 properties were reopened.

The following settings were restored:

- Obtain an IP address automatically.
- Obtain DNS server address automatically.

The DNS resolver cache was cleared:

```cmd
ipconfig /flushdns
```

DNS name resolution was tested again:

```cmd
nslookup google.com
```

### Resolution

Automatic DNS configuration was restored, the DNS resolver cache was cleared, and DNS verification was performed.

**Incident Status:** Resolved

## 8. Incident 3 — DHCP Lease Release and Renewal

### Reported Issue

The workstation requires a refreshed DHCP lease as part of an IP configuration troubleshooting exercise.

### Troubleshooting Procedure

The existing DHCP-assigned IPv4 address was released:

```cmd
ipconfig /release
```

The network configuration was inspected:

```cmd
ipconfig /all
```

A DHCP renewal was then initiated:

```cmd
ipconfig /renew
```

The updated configuration was verified:

```cmd
ipconfig /all
```

### DHCP Renewal Results

| Configuration | Result |
|---|---|
| DHCP Enabled | Yes |
| IPv4 Address | 10.0.2.15 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 10.0.2.2 |
| DHCP Server | 10.0.2.2 |
| Primary IPv4 DNS | 75.75.75.75 |
| Secondary IPv4 DNS | 75.75.76.76 |

The DHCP server reassigned the same IPv4 address to the workstation.

Receiving the same IPv4 address after a DHCP renewal is normal behavior.

### Connectivity Verification

```cmd
ping 8.8.8.8
```

| Metric | Result |
|---|---|
| Packets Sent | 4 |
| Packets Received | 4 |
| Packet Loss | 0% |
| Average Response Time | 15 ms |

### Resolution

The DHCP-assigned IPv4 configuration was successfully restored, and external connectivity was verified.

**Incident Status:** Resolved

## 9. Final Connectivity Verification

Following the completion of all troubleshooting exercises, final verification was performed.

### DNS Verification

```cmd
nslookup google.com 75.75.75.75
```

This test was performed to verify name resolution through the restored primary IPv4 DNS server.

### End-User Functionality Test

Microsoft Edge was opened, and the following website was accessed:

```text
https://www.google.com
```

The final verification exercises were completed to confirm that the workstation was ready for normal use.

## 10. Troubleshooting Methodology

The following structured troubleshooting methodology was applied throughout the lab:

1. Identify the reported problem.
2. Establish a baseline network configuration.
3. Investigate potential causes.
4. Perform targeted diagnostic tests.
5. Identify the simulated fault.
6. Implement appropriate corrective actions.
7. Verify restored functionality.
8. Document findings and resolution.

## 11. Technical Skills Demonstrated

- Windows 11 network administration.
- VirtualBox network adapter configuration.
- TCP/IP configuration analysis.
- IPv4 addressing and subnet mask identification.
- Default gateway verification.
- DHCP configuration analysis.
- DHCP lease release and renewal.
- DNS configuration and troubleshooting.
- DNS resolver cache management.
- ICMP connectivity testing.
- Packet loss and latency analysis.
- Network route analysis.
- Network adapter troubleshooting.
- Fault isolation.
- End-user connectivity verification.
- Help Desk incident documentation.
- Structured technical troubleshooting.


## 12. Screenshot Evidence

### Initial Network Diagnostics

- [01 — VirtualBox Network Adapter Configuration](01-virtualbox-network-adapter-configuration.png)
- [02 — Initial IP Configuration](02-initial-ip-configuration.png)
- [03 — Default Gateway Connectivity Test](03-default-gateway-connectivity-test.png)
- [04 — External IP Connectivity Test](04-external-ip-connectivity-test.png)
- [05 — DNS Name Resolution Test](05-dns-name-resolution-test.png)
- [06 — Network Route Traceroute Test](06-network-route-traceroute-test.png)

### Incident 1 — Network Cable Disconnection

- [07 — Simulated Network Cable Disconnection](07-simulated-network-cable-disconnection.png)
- [08 — Network Adapter Media Disconnected](08-network-adapter-media-disconnected.png)
- [09 — External Connectivity Failure](09-external-connectivity-failure.png)
- [10 — Virtual Network Cable Reconnected](10-virtual-network-cable-reconnected.png)
- [11 — Network IP Configuration Restored](11-network-ip-configuration-restored.png)
- [12 — External Network Connectivity Restored](12-external-network-connectivity-restored.png)

### Incident 2 — DNS Troubleshooting

- [13 — Original IPv4 DNS Configuration](13-original-ipv4-dns-configuration.png)
- [14 — Incorrect DNS Server Configuration](14-incorrect-dns-server-configuration.png)
- [15 — Incorrect DNS Configuration Verification](15-incorrect-dns-configuration-verification.png)
- [16 — External Connectivity During DNS Failure](16-external-connectivity-during-dns-failure.png)
- [17 — DNS Name Resolution Failure](17-dns-name-resolution-failure.png)
- [18 — Automatic DNS Configuration Restored](18-automatic-dns-configuration-restored.png)
- [19 — DNS Resolver Cache Flushed](19-dns-resolver-cache-flushed.png)
- [20 — DNS Name Resolution Restored](20-dns-name-resolution-restored.png)

### Incident 3 — DHCP Troubleshooting

- [21 — DHCP IP Address Released](21-dhcp-ip-address-released.png)
- [22 — Network Configuration After DHCP Release](22-network-configuration-after-dhcp-release.png)
- [23 — DHCP IP Address Renewed](23-dhcp-ip-address-renewed.png)
- [24 — DHCP Network Configuration Restored](24-dhcp-network-configuration-restored.png)
- [25 — External Connectivity After DHCP Renewal](25-external-connectivity-after-dhcp-renewal.png)

### Final Functionality Verification

- [26 — Final DNS Resolution Verification](26-final-dns-resolution-verification.png)
- [27 — Final Browser Connectivity Verification](27-final-browser-connectivity-verification.png)


### Resolution Summary

Investigated three simulated network troubleshooting scenarios involving a disconnected virtual network cable, an incorrect IPv4 DNS server configuration, and DHCP lease management.

Utilized Windows networking utilities and VirtualBox administration tools to isolate faults, restore network configuration, and verify external connectivity.

The final external IPv4 connectivity test returned zero packet loss.

## 14. Lessons Learned

- Successful IP connectivity does not necessarily indicate successful DNS resolution.
- DNS troubleshooting should distinguish between IP reachability and hostname resolution.
- Incorrect DNS settings can cause name resolution failures without interrupting external IP connectivity.
- A disconnected network adapter can prevent normal network communication.
- DHCP renewal may assign the same IPv4 address previously used by the workstation.
- Intermediate traceroute timeouts do not necessarily indicate destination connectivity failure.
- Establishing a baseline before implementing changes improves troubleshooting accuracy.
- Connectivity should be verified after corrective actions are implemented.

## 15. Conclusion

This lab strengthened practical Tier 1 Help Desk networking and troubleshooting skills through controlled fault simulation, command-line diagnostics, network configuration management, and corrective actions.

The exercises demonstrated the ability to investigate network connectivity issues, distinguish DNS failures from general IP connectivity problems, manage DHCP-assigned configurations, and document technical resolutions.

**Practical Lab Status: Completed**

---

## Disclaimer

This project was completed in a controlled virtual home lab environment for educational and professional development purposes. All Help Desk incidents were simulated, and no real customer information was used.
