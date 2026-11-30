# Lab 01 — Windows Performance Diagnostics & Optimization

## Project Overview

This hands-on lab simulates a Tier 1 Help Desk support scenario involving a Windows 11 workstation experiencing slow performance, high CPU utilization, and occasional freezing.

The objective was to investigate system resource utilization, identify potential performance bottlenecks, implement corrective actions, and verify system performance.

## 1. Lab Environment

| Component | Configuration |
|---|---|
| Host Computer | Dell Latitude 5420 |
| Processor | Intel Core i5-1145G7 |
| Host RAM | 16 GB |
| Host Storage | 512 GB SSD |
| Virtualization Software | Oracle VirtualBox |
| Guest Operating System | Windows 11 Pro |
| VM Memory | 6 GB |
| Virtual Processors | 2 |
| Virtual Disk | 80 GB |
| Administrator Account | LabAdmin |

## 2. Simulated Help Desk Ticket

**Ticket ID:** HD-001  
**Employee:** John Smith (Simulated)  
**Department:** Human Resources  
**Priority:** Medium  
**Status:** Resolved in lab testing

**Reported Issue:**

"My computer has been running slowly. Applications take longer than usual to open, and sometimes my computer freezes."

**Troubleshooting Objectives:**

- Investigate CPU utilization.
- Examine memory consumption.
- Evaluate disk activity and response time.
- Identify applications contributing to startup and background activity.
- Implement appropriate corrective actions.
- Verify system performance following optimization.

## 3. Initial System Diagnostics

Windows Task Manager was used to establish baseline performance measurements.

### Initial Findings

| Resource | Initial Measurement |
|---|---:|
| CPU Utilization | 91–100% |
| Memory Utilization | 43% |
| Memory in Use | 2.6 GB |
| Disk Active Time | 9% |
| Disk Response Time | 110 ms |
| Disk Write Speed | 350 KB/s |

CPU utilization fluctuated significantly during the initial investigation.

Memory utilization remained relatively stable, while disk activity was low during the captured observation.

### CPU Investigation

Task Manager and Resource Monitor were used to investigate CPU consumption.

Notable observations included:

- OneDrive appeared among the highest CPU-consuming background applications.
- OneDrive recorded approximately 22.9% CPU utilization in an initial Task Manager observation.
- Resource Monitor showed OneDrive.exe with an average CPU reading of approximately 10.36 in the captured view.
- System Interrupts also showed noticeable CPU activity.

These observations identified OneDrive as a potential contributor, but did not establish it as the sole cause of the high CPU utilization.

## 4. Memory Diagnostics

Task Manager Performance monitoring showed:

| Memory Metric | Result |
|---|---:|
| Total Memory | 6.0 GB |
| In Use | 2.6 GB |
| Available | 3.4 GB |
| Committed | 2.0 / 7.6 GB |
| Cached | 2.1 GB |
| Paged Pool | 174 MB |
| Non-Paged Pool | 135 MB |

Memory utilization remained stable during the observation period.

No obvious memory bottleneck was identified.

## 5. Disk Diagnostics

The virtual disk was examined through Task Manager Performance monitoring.

| Disk Metric | Result |
|---|---:|
| Disk Type | HDD (SATA) |
| Virtual Capacity | 80 GB |
| Active Time | 9% |
| Average Response Time | 110 ms |
| Read Speed | 0 KB/s |
| Write Speed | 350 KB/s |

Disk utilization was relatively low during the captured observation. The response time was noted for monitoring, but there was insufficient evidence to establish a sustained disk bottleneck.

## 6. Startup Application Investigation

Task Manager Startup Apps was used to review applications configured to launch automatically.

Applications observed included:

- Microsoft Edge — Enabled, High startup impact.
- OneDrive — Enabled, High startup impact.
- SecurityHealthSystray — Enabled, Low startup impact.
- VBoxTray — Enabled, Low startup impact.
- Microsoft Teams — Disabled.
- Microsoft 365 Copilot — Disabled.
- Terminal — Disabled.
- Xbox — Disabled.

OneDrive was selected for further investigation because of its startup impact and previously observed CPU consumption.

SecurityHealthSystray and VBoxTray were left enabled.

## 7. Corrective Action

**Action Performed:**

OneDrive automatic startup was disabled through Task Manager.

The application was not uninstalled, and its files were not deleted.

The virtual machine was restarted to apply the startup configuration change.

## 8. Post-Optimization Performance Verification

After restarting the virtual machine, Task Manager was used to evaluate system performance again.

### Before and After Comparison

| Measurement | Before | After Restart |
|---|---:|---:|
| CPU Utilization | 100% | 12% |
| Memory Utilization | 43% | 38% |
| Memory in Use | 2.6 GB | 2.3 GB |
| Processes | 134 | 130 |
| Threads | 1,498 | 1,435 |
| Handles | 55,274 | 52,124 |

The initial post-restart CPU reading decreased from 100% to 12%.

During subsequent functional testing, CPU utilization fluctuated and briefly reached 84% before returning to lower levels.

The improvement was observed following the OneDrive startup change and restart. However, additional controlled testing would be necessary to attribute the entire improvement specifically to OneDrive.

## 9. Functional Testing

The following applications were opened and tested:

- File Explorer
- Microsoft Edge
- Notepad

**Test Results:**

- Applications opened successfully.
- No freezing was reported.
- No noticeable lag was reported.
- Switching between applications was smooth.
- CPU utilization returned to approximately 26% in the captured functional test.

**Functional Test Result:** Passed.

## 10. Ticket Resolution

The simulated support ticket was marked resolved following the corrective action and successful functional testing.

**Resolution Summary:**

Investigated elevated CPU utilization using Task Manager and Resource Monitor. Reviewed startup applications and identified OneDrive as a potential contributor to background CPU activity. Disabled OneDrive automatic startup and restarted the workstation. Subsequent performance monitoring showed reduced CPU utilization, and functional testing confirmed that applications opened and switched without noticeable delays or freezing.

**Final Status:** Resolved in lab testing.

## 11. Technical Skills Demonstrated

- Windows 11 administration
- Oracle VirtualBox configuration
- Task Manager diagnostics
- Resource Monitor investigation
- CPU performance analysis
- Memory utilization analysis
- Disk performance monitoring
- Startup application management
- Windows troubleshooting
- Performance verification
- Help Desk ticket documentation

## 12. Lessons Learned

This lab reinforced the importance of gathering diagnostic evidence before implementing corrective actions.

It also demonstrated how Task Manager and Resource Monitor can help identify resource utilization patterns, investigate background processes, and verify system performance following configuration changes.

A successful troubleshooting process requires investigation, corrective action, and verification rather than assuming that the first suspected cause is necessarily the root cause.

---

*This project was completed in a personal virtualized Windows 11 lab environment using a simulated Tier 1 Help Desk support scenario.*
