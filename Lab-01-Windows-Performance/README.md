# Lab 1 — Windows Performance Diagnostics & Optimization

## Overview

This section documents the investigation and troubleshooting of a simulated Windows 11 workstation experiencing high CPU utilization and reported performance issues.

The objective was to identify potential resource bottlenecks, investigate background applications, implement a corrective action, and verify system performance.

## Diagnostic Tools Used

- Windows Task Manager
- Windows Resource Monitor
- Windows Startup Apps
- Windows Performance monitoring

## 1. Initial System Investigation

Task Manager was used to establish baseline system performance.

Initial observations included:

| Resource | Finding |
|---|---|
| CPU | Repeatedly reached 91–100% |
| Memory | Approximately 43% utilization |
| Disk | Approximately 9% active time |
| Background Activity | OneDrive showed elevated CPU consumption |

## 2. CPU Investigation

Resource Monitor was used to examine CPU-consuming processes.

Notable observations included:

- OneDrive.exe: approximately 10.36 average CPU reading
- System Interrupts: approximately 8.83 average CPU reading
- svchost.exe: approximately 4.49 average CPU reading
- System: approximately 2.57 average CPU reading

OneDrive was identified as a potential contributor to elevated CPU utilization.

## 3. Memory Analysis

Memory utilization remained relatively stable during monitoring.

- Total allocated VM memory: 6 GB
- Initial memory usage: approximately 2.6 GB
- Available memory: approximately 3.4 GB

No obvious memory bottleneck was identified.

## 4. Disk Analysis

Disk activity was reviewed using Task Manager.

- Active time: approximately 9%
- Average response time: approximately 110 ms
- Read speed: 0 KB/s
- Write speed: approximately 350 KB/s

There was insufficient evidence of sustained disk saturation.

## 5. Startup Application Investigation

The Startup Apps section revealed that OneDrive and Microsoft Edge were enabled and reported high startup impact.

OneDrive was selected for further investigation based on its startup impact and previously observed CPU activity.

## 6. Corrective Action

OneDrive automatic startup was disabled through Task Manager.

The virtual machine was restarted to apply the change.

OneDrive was not uninstalled, and no files were deleted.

## 7. Performance Verification

Following the restart, system performance was monitored again.

| Metric | Before | Initial After |
|---|---:|---:|
| CPU Utilization | 100% | 12% |
| Memory Utilization | 43% | 38% |
| Memory in Use | 2.6 GB | 2.3 GB |
| Running Processes | 134 | 130 |
| Threads | 1,498 | 1,435 |

During subsequent functional testing, CPU utilization briefly reached 84% before returning to approximately 26%.

## 8. Functional Testing

The following applications were opened and tested:

- File Explorer
- Microsoft Edge
- Notepad

**Results:**

- Applications opened successfully.
- No freezing was reported.
- No noticeable lag or delays occurred.
- Switching between applications was smooth.

**Functional Test:** Passed.

## 9. Conclusion

The investigation identified elevated CPU utilization and OneDrive background activity as areas requiring attention.

After disabling OneDrive automatic startup and restarting the virtual machine, CPU utilization decreased substantially in the initial post-restart observation.

Functional testing confirmed that the applications operated without noticeable freezing or delays.

Although performance improved, the investigation did not conclusively establish OneDrive as the sole cause of the original CPU utilization.

**Final Lab Result:** Corrective action implemented and functional testing passed.

---

*This project demonstrates independent Windows performance troubleshooting using a simulated Tier 1 Help Desk scenario.*
