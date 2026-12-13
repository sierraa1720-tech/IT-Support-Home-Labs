# IT Support Home Labs

## Portfolio Status

**Completed – All Seven Practical Labs and Virtual Machine Setup**

## About This Portfolio

This repository showcases my hands-on technical experience in IT support, Windows administration, network troubleshooting, Active Directory, Windows Server, and Group Policy Management.

Each project was completed within a simulated virtual lab environment using Oracle VirtualBox and documented with technical procedures, troubleshooting findings, configuration details, verification results, and screenshot evidence.

The portfolio demonstrates my ability to investigate technical issues, implement corrective actions, verify resolutions, and document technical solutions.

## Professional Background

- Five years of customer service experience.
- Per Scholas IT Support training graduate.
- CompTIA A+ Core 2 exam passed.
- CompTIA A+ Core 1 preparation in progress.
- Google IT Support coursework.
- AI IT Support training.
- Hands-on experience through technical training and independent home lab projects.

## Home Lab Projects

| Lab | Project | Status |
|---|---|---|
| Setup | [Windows 11 Virtual Machine Setup](01-VM-Setup/README.md) | Completed |
| 01 | [Windows Performance Diagnostics & Optimization](Lab-01-Windows-Performance/README.md) | Completed |
| 02 | [Windows User Account Management](Lab-02-Windows-User-Account-Management/README.md) | Completed |
| 03 | [Network Troubleshooting](Lab-03-Network-Troubleshooting/README.md) | Completed |
| 04 | [Printer Troubleshooting](Lab-04-Printer-Troubleshooting/README.md) | Completed |
| 05 | [Windows Server 2022 Deployment & Configuration](Lab-05-Windows-Server-2022/README.md) | Completed |
| 06 | [Active Directory Administration](Lab-06-Active-Directory-Administration/README.md) | Completed |
| 07 | [Group Policy Management](Lab-07-Group-Policy-Management/README.md) | Completed |

## Portfolio Highlights

- Seven completed practical IT support labs.
- Windows 11 virtual machine deployment and configuration.
- Windows Server 2022 deployment and administration.
- Active Directory domain creation and management.
- Domain-joined workstation configuration.
- Centralized computer and user Group Policy administration.
- Technical troubleshooting and remediation.
- Configuration verification and functional testing.
- Detailed technical documentation and screenshot evidence.

## Home Lab Environment

### Virtual Machine Infrastructure

The home lab consists of two interconnected virtual machines deployed using Oracle VirtualBox.

| Virtual Machine | Operating System | Hostname | Purpose |
|---|---|---|---|
| Windows 11 Help Desk Lab | Windows 11 Pro | WIN11HELPDESK | End-user support, workstation administration, troubleshooting, and Group Policy testing |
| Windows Server 2022 | Windows Server 2022 | SRV-DC01 | Domain controller, Active Directory, DNS, and centralized Group Policy administration |

Both virtual machines communicate through a virtual network within the sierra.local Active Directory domain environment.

This infrastructure simulates an enterprise client-server environment, providing hands-on experience with centralized administration, domain authentication, workstation management, and technical troubleshooting.
### Physical Host

| Component | Configuration |
|---|---|
| Computer | Dell Latitude 5420 |
| Processor | Intel Core i5-1145G7 |
| Memory | 16 GB RAM |
| Storage | 512 GB SSD |
| Virtualization Platform | Oracle VirtualBox |

### Windows 11 Workstation

| Component | Configuration |
|---|---|
| Operating System | Windows 11 Pro |
| Hostname | WIN11HELPDESK |
| Virtual Memory | 6 GB |
| Virtual Processors | 2 |
| Virtual Storage | 80 GB |
| Domain | sierra.local |

### Windows Server Environment

| Component | Configuration |
|---|---|
| Operating System | Windows Server 2022 |
| Domain Controller | SRV-DC01 |
| Active Directory Domain | sierra.local |
| Domain Controller IP | 192.168.56.10 |
| Server Roles | Active Directory Domain Services, DNS |
| Management Tools | Active Directory Users and Computers, Group Policy Management, DNS Manager |

## Technical Skills Demonstrated

### Windows Administration

- Windows operating system installation and configuration.
- Virtual machine deployment.
- Windows performance diagnostics.
- Task Manager and Resource Monitor analysis.
- Startup application management.
- Windows services administration.
- Local user and group management.
- Administrative permissions and access control.
- Windows Registry verification.
- Windows Update verification.

### Network Troubleshooting

- TCP/IP fundamentals.
- IPv4 configuration.
- DHCP configuration and troubleshooting.
- DNS configuration and troubleshooting.
- Network connectivity diagnostics.
- Network adapter configuration.
- Virtual networking.
- Domain controller discovery.
- Active Directory DNS record verification.

### Printer Troubleshooting

- Printer installation and configuration.
- Print Spooler service management.
- Printer service troubleshooting.
- Printer properties and driver verification.
- Printer port review.
- Functional printing verification.

### Active Directory Administration

- Active Directory Domain Services installation.
- Domain controller deployment.
- Active Directory forest and domain configuration.
- Organizational Unit creation and management.
- Domain user account administration.
- Security group creation and management.
- Password resets.
- Account enablement and disablement.
- Domain-joined workstation administration.
- Domain authentication verification.
- Domain controller health diagnostics.

### Group Policy Management

- Group Policy Object creation.
- GPO linking to Organizational Units.
- Computer-level security policy configuration.
- User-level administrative restrictions.
- Group Policy application troubleshooting.
- Security filtering verification.
- Group Policy Results analysis.
- Workstation inactivity lock configuration.
- Interactive logon security configuration.
- User access restriction enforcement.
- Policy rollback and access restoration.

### Technical Troubleshooting

- System performance investigation.
- Network connectivity troubleshooting.
- DNS resolution troubleshooting.
- Windows service troubleshooting.
- Domain authentication troubleshooting.
- Domain controller time synchronization.
- Group Policy configuration troubleshooting.
- Root cause investigation.
- Corrective action implementation.
- Post-remediation verification.
- Technical documentation.

## Tools and Technologies

| Category | Tools and Technologies |
|---|---|
| Virtualization | Oracle VirtualBox |
| Operating Systems | Windows 11 Pro, Windows Server 2022 |
| System Administration | Task Manager, Resource Monitor, Device Manager, Services |
| Account Administration | Local Users and Groups, Active Directory Users and Computers |
| Enterprise Administration | Server Manager, Active Directory Domain Services, DNS Manager |
| Group Policy | Group Policy Management Console, Group Policy Management Editor |
| Command-Line Tools | Command Prompt, Windows PowerShell |
| Network Diagnostics | ipconfig, ping, nslookup, nltest |
| Domain Diagnostics | dcdiag, w32tm |
| Policy Diagnostics | gpupdate, gpresult |
| Configuration Verification | Windows Registry, reg query |
| Documentation | GitHub, Markdown, screenshot evidence |

## Selected Troubleshooting Achievements

### Windows Performance Optimization

Investigated elevated CPU utilization and startup application impact using Task Manager and Resource Monitor.

Implemented startup configuration changes and performed post-remediation performance and functional testing.

### Network Connectivity and DNS Troubleshooting

Diagnosed simulated network connectivity and DNS resolution failures.

Restored network configuration and verified successful connectivity through command-line diagnostics and functional testing.

### Printer Service Recovery

Investigated a simulated printing service failure involving the Windows Print Spooler.

Restored the service and verified successful printer functionality.

### Active Directory Domain Connectivity

Investigated DNS configuration and domain controller discovery failures during workstation domain integration.

Corrected the effective workstation DNS configuration and verified successful domain controller discovery, domain joining, and domain authentication.

### Group Policy Time Synchronization Recovery

Diagnosed a computer Group Policy application failure associated with a significant clock discrepancy between the domain controller and Windows 11 workstation.

Corrected the domain controller time configuration and resynchronized the workstation.

Reduced the measured time offset from approximately 10,791 seconds to approximately seven seconds.

Verified successful Group Policy application following remediation.

### User Group Policy Troubleshooting and Access Restoration

Investigated a user Group Policy application failure by reviewing GPO linking, security filtering, Organizational Unit placement, and administrative template configuration.

Corrected the user policy configuration and verified successful enforcement of a Control Panel access restriction.

Performed policy rollback and verified successful restoration of user access.

## Troubleshooting Methodology

Each lab follows a structured technical troubleshooting methodology:

1. Identify the problem.
2. Gather relevant diagnostic information.
3. Establish potential causes.
4. Investigate system configurations.
5. Implement targeted corrective actions.
6. Verify successful remediation.
7. Perform functional testing.
8. Document findings, actions, and results.

This approach emphasizes systematic investigation, controlled configuration changes, and evidence-based verification.

## Project Documentation

Each practical lab includes relevant documentation such as:

- Project overview.
- Simulated technical support scenario.
- Technical objectives.
- Lab environment.
- Configuration procedures.
- Commands and utilities used.
- Troubleshooting findings.
- Corrective actions.
- Verification results.
- Technical skills demonstrated.
- Screenshot evidence.
- Final project summary.

## Certifications and Technical Training

| Certification or Training | Status |
|---|---|
| CompTIA A+ Core 2 | Exam Passed |
| CompTIA A+ Core 1 | In Progress |
| Per Scholas IT Support Training | Completed |
| Google IT Support Coursework | Completed |
| AI IT Support Training | Completed |
| Independent IT Support Home Lab Portfolio | Completed |

## Professional Strengths

- Customer service and technical communication.
- Problem-solving and analytical thinking.
- Technical troubleshooting.
- Attention to detail.
- Documentation and recordkeeping.
- Independent learning.
- Persistence during technical challenges.
- Ability to communicate technical information clearly.
- Commitment to continuous professional development.

## Career Objectives

I am pursuing opportunities in information technology where I can combine my customer service experience with my technical training and hands-on IT support skills.

I am particularly interested in opportunities involving:

- Tier 1 Help Desk Support
- IT Support Technician
- Service Desk Analyst
- Technical Support Specialist
- Desktop Support Technician
- IT Operations Support

My goal is to continue developing practical enterprise IT experience while completing my CompTIA A+ certification and expanding my technical capabilities.

## Continuous Professional Development

Following completion of this home lab portfolio, my current priorities include:

- Completing CompTIA A+ Core 1 preparation.
- Obtaining full CompTIA A+ certification.
- Pursuing entry-level IT support opportunities.
- Applying technical troubleshooting skills in professional IT environments.
- Continuing professional development in enterprise infrastructure and cybersecurity.

## Portfolio Completion Summary

| Project Category | Status |
|---|---|
| Virtual Machine Setup | Completed |
| Windows Administration Labs | Completed |
| Network Troubleshooting | Completed |
| Printer Troubleshooting | Completed |
| Windows Server Deployment | Completed |
| Active Directory Administration | Completed |
| Group Policy Management | Completed |
| Technical Documentation | Completed |
| Screenshot Evidence | Completed |

**Total Practical Labs Completed: 7**

**Total Documented Projects: 8, including virtual machine setup**

## Disclaimer

All projects were completed within a simulated home lab environment for educational and professional development purposes.

All accounts, systems, configurations, and troubleshooting scenarios were created for technical training.

No production systems, confidential business information, or real customer data were used.
