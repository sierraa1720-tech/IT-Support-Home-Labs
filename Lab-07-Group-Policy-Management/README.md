# Lab 07 – Group Policy Management

## Lab Status

**Completed**

## Overview

This lab demonstrates centralized computer and user configuration management using Group Policy within a Windows Server 2022 Active Directory domain environment.

The project includes Group Policy Object creation, Organizational Unit linking, workstation security enforcement, user access restrictions, troubleshooting, policy verification, and configuration rollback.

## Scenario

An organization requires centralized management of domain-joined workstations and employee accounts to maintain consistent security configurations and administrative restrictions.

As an IT Support Technician, I was responsible for implementing workstation security policies, restricting unauthorized access to system settings, troubleshooting Group Policy application failures, and restoring user access when administrative restrictions were no longer required.

## Objectives

- Create and configure Group Policy Objects (GPOs).
- Link GPOs to appropriate Organizational Units.
- Configure computer-level security policies.
- Configure user-level administrative restrictions.
- Diagnose and resolve Group Policy application failures.
- Troubleshoot domain controller time synchronization.
- Verify successful Group Policy deployment.
- Validate security settings through registry queries.
- Test workstation security enforcement.
- Perform policy rollback and restore user access.
- Document troubleshooting procedures and technical results.

## Lab Environment

| Component | Configuration |
|---|---|
| Virtualization Platform | Oracle VirtualBox |
| Host Computer | Dell Latitude 5420 |
| Server Operating System | Windows Server 2022 |
| Client Operating System | Windows 11 Pro |
| Domain Controller | SRV-DC01 |
| Active Directory Domain | sierra.local |
| Domain Controller IP Address | 192.168.56.10 |
| Workstation | WIN11HELPDESK |
| Domain User | Alex Morgan |
| Domain Username | amorgan |
| User Organizational Unit | Helpdesk |
| Computer Organizational Unit | Workstations |
| Security Group | Helpdesk-Staff |

## Tools and Technologies

- Windows Server 2022
- Windows 11 Pro
- Active Directory Domain Services
- Group Policy Management Console
- Group Policy Management Editor
- Active Directory Users and Computers
- Windows Time Service
- Windows Registry
- Windows PowerShell
- Command Prompt
- Oracle VirtualBox
- GitHub

## Implementation

### 1. Group Policy Management Configuration

Accessed the Group Policy Management Console on the Windows Server 2022 domain controller.

Reviewed the Active Directory domain structure and identified the Workstations and Helpdesk Organizational Units.

Separate Group Policy Objects were created for computer security settings and user-level administrative restrictions.

This approach allowed computer and user policies to be managed independently without modifying the Default Domain Policy.

### 2. Workstation Security Policy Creation

Created a Group Policy Object named:

**Workstation Security Policy**

Linked the GPO to the Workstations Organizational Unit containing the domain-joined Windows 11 workstation.

Configured computer security settings through the following Group Policy location:

    Computer Configuration
    └── Policies
        └── Windows Settings
            └── Security Settings
                └── Local Policies
                    └── Security Options

The following security policies were configured:

| Policy | Configuration |
|---|---|
| Interactive logon: Machine inactivity limit | 300 seconds |
| Interactive logon: Don't display last signed-in | Enabled |

The inactivity limit was configured to automatically lock the workstation after five minutes without user interaction.

The interactive logon policy was configured to prevent the last signed-in username from being displayed during applicable sign-in scenarios.

### 3. Initial Group Policy Application Failure

Attempted to refresh Group Policy on the Windows 11 domain-joined workstation using the following command:

    gpupdate /force

The computer policy update failed because Windows detected that the workstation clock was not synchronized with the domain controller.

The user policy update completed successfully during the initial attempt.

The reported clock synchronization problem prevented successful computer Group Policy processing and required additional investigation.

### 4. Windows Time Service Diagnostics

Used Windows Time Service diagnostic commands to investigate the synchronization failure.

Queried the workstation's current time synchronization status:

    w32tm /query /status

The diagnostic output identified SRV-DC01.sierra.local as the configured time source.

Additional diagnostic information included:

| Diagnostic | Observed Result |
|---|---|
| Time Source | SRV-DC01.sierra.local |
| Reference IP Address | 192.168.56.10 |
| Stratum | 2 |
| Root Dispersion | Approximately 10,813 seconds |

Although the workstation identified the correct domain controller as its time source, the large root dispersion indicated a significant time synchronization problem.

Performed a direct time offset comparison:

    w32tm /stripchart /computer:SRV-DC01.sierra.local /dataonly /samples:5

The diagnostic results showed an offset of approximately 10,791 seconds, representing a clock discrepancy of nearly three hours.

This discrepancy exceeded the default five-minute Kerberos clock tolerance.

### 5. Domain Controller Date and Time Investigation

Accessed Windows PowerShell as Administrator on Windows Server 2022.

Reviewed the domain controller's date, time, and time zone configuration using:

    Get-Date

    Get-TimeZone

Identified that the domain controller was configured for Pacific Standard Time instead of Eastern Standard Time.

Corrected the time zone using:

    Set-TimeZone -Id "Eastern Standard Time"

After correcting the time zone, the domain controller displayed a time approximately three hours ahead of the physical host computer.

This confirmed that the issue involved an actual clock discrepancy rather than only a difference in displayed time zones.

### 6. Domain Controller Clock Correction

Manually corrected the domain controller clock within the virtual lab environment using:

    Set-Date -Date (Get-Date).AddHours(-3)

Verified the corrected date, time, and time zone configuration:

    Get-Date

    Get-TimeZone

The domain controller clock was adjusted to approximately match the physical host computer.

Returned to the Windows 11 workstation and initiated time resynchronization:

    w32tm /resync /rediscover

The resynchronization command completed successfully.

Repeated the direct time offset diagnostic:

    w32tm /stripchart /computer:SRV-DC01.sierra.local /dataonly /samples:5

The measured time discrepancy was reduced from approximately 10,791 seconds to approximately seven seconds.

### 7. Time Synchronization Results

| Diagnostic | Before Remediation | After Remediation |
|---|---|---|
| Time Offset | Approximately 10,791 seconds | Approximately 7 seconds |
| Clock Discrepancy | Nearly 3 hours | Approximately 7 seconds |
| Kerberos Default Clock Tolerance | Exceeded | Within tolerance |
| Computer Group Policy Update | Failed | Successful |

The corrective actions reduced the clock discrepancy sufficiently for successful Group Policy processing.

Retried the Group Policy update:

    gpupdate /force

Both computer and user policy updates completed successfully.

### 8. Computer Group Policy Verification

Verified the applied computer Group Policy Objects using:

    gpresult /r /scope computer

The results confirmed successful application of:

- Workstation Security Policy
- Default Domain Policy

The policy source was identified as SRV-DC01.sierra.local.

This confirmed that the Windows 11 workstation successfully received the centralized security configuration.

### 9. Windows Registry Verification

Verified the individual computer security settings through Windows Registry queries.

Queried the configured machine inactivity limit:

    reg query "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" /v InactivityTimeoutSecs

Queried the interactive logon configuration:

    reg query "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" /v DontDisplayLastUserName

The following results were verified:

| Registry Value | Data Type | Result |
|---|---|---|
| InactivityTimeoutSecs | REG_DWORD | 0x12c |
| DontDisplayLastUserName | REG_DWORD | 0x1 |

The hexadecimal value 0x12c represents 300 seconds.

The value 0x1 confirmed that the configured interactive logon restriction was enabled.

These results verified that the individual security settings were deployed to the Windows 11 workstation.

### 10. Workstation Security Functional Testing

Restarted the Windows 11 workstation and signed in using the standard domain user account.

Allowed the workstation to remain inactive for the configured five-minute period.

Observed the workstation automatically locking and requiring authentication to regain access.

This functional test demonstrated the operation of the configured machine inactivity policy.

The captured lock screen documents the locked state, while the configured inactivity duration was independently verified through the registry.

### 11. User-Level Group Policy Creation

Created a separate Group Policy Object named:

**Helpdesk User Restrictions**

Linked the GPO to the Helpdesk Organizational Unit containing the Alex Morgan domain user account.

The intended restriction was:

**Prohibit access to Control Panel and PC settings**

This policy was selected to demonstrate centralized administrative restrictions for standard domain users.

### 12. Initial User Group Policy Application

Signed in to the Windows 11 workstation using Alex Morgan's standard domain account.

Refreshed user Group Policy using:

    gpupdate /target:user /force

The user policy update completed successfully.

However, additional verification using:

    gpresult /r /scope user

Showed that no user-level Group Policy Objects had been applied.

The Applied Group Policy Objects section displayed N/A.

This demonstrated that a successful Group Policy refresh does not necessarily confirm that a specific GPO has been applied.

### 13. User Group Policy Troubleshooting

Investigated the following potential causes:

- Disabled GPO link.
- Incorrect security filtering.
- Incorrect Organizational Unit placement.
- Missing user policy configuration.
- Incorrect administrative template location.

Verified that the Helpdesk User Restrictions GPO link was enabled.

Confirmed that Authenticated Users was included in the GPO security filtering configuration.

Used Active Directory Users and Computers to verify that Alex Morgan was located within the Helpdesk Organizational Unit.

Reviewed the GPO Settings tab and discovered that no user policy settings had been configured.

Further investigation identified that the required administrative template was located under User Configuration rather than Computer Configuration.

Navigated to the correct policy location:

    User Configuration
    └── Policies
        └── Administrative Templates
            └── Control Panel

Located and enabled:

**Prohibit access to Control Panel and PC settings**

Applied and saved the corrected policy configuration.

### 14. Successful User Group Policy Application

Returned to the Windows 11 workstation and refreshed the user policy:

    gpupdate /target:user /force

Verified the applied user Group Policy Objects:

    gpresult /r /scope user

The results confirmed that Helpdesk User Restrictions was successfully applied.

The output also confirmed Alex Morgan's membership in the Helpdesk-Staff security group.

Local Group Policy was listed as Not Applied (Empty), which was unrelated to the successful application of the domain-based Helpdesk User Restrictions GPO.

### 15. User Restriction Enforcement Testing

Attempted to launch Control Panel under Alex Morgan's standard domain user account using:

    control.exe

Windows displayed the following restriction message:

> This operation has been cancelled due to restrictions in effect on this computer. Please contact your system administrator.

This confirmed that the centralized user restriction was successfully enforced.

The standard domain user was prevented from accessing Control Panel through the configured Group Policy setting.

### 16. Policy Rollback and Access Restoration

Attempted to reverse the administrative restriction by changing the policy setting to Disabled.

During the initial verification attempt, Control Panel access remained restricted.

Returned to Group Policy Management on Windows Server 2022 and changed the policy setting to:

**Not Configured**

Subsequent verification confirmed that Control Panel access was restored under Alex Morgan's standard domain account.

The final policy configuration was captured for documentation.

The Workstation Security Policy remained separately configured and was not modified during the user restriction rollback.

This demonstrated the ability to implement, troubleshoot, enforce, and reverse centralized administrative restrictions.

## Commands Used

### Group Policy Management Console

    gpmc.msc

### Active Directory Users and Computers

    dsa.msc

### Windows Time Service Status

    w32tm /query /status

### Domain Controller Time Offset Diagnostics

    w32tm /stripchart /computer:SRV-DC01.sierra.local /dataonly /samples:5

### Domain Controller Date Verification

    Get-Date

### Domain Controller Time Zone Verification

    Get-TimeZone

### Time Zone Correction

    Set-TimeZone -Id "Eastern Standard Time"

### Domain Controller Clock Correction

    Set-Date -Date (Get-Date).AddHours(-3)

### Windows Time Resynchronization

    w32tm /resync /rediscover

### Computer and User Group Policy Refresh

    gpupdate /force

### User Group Policy Refresh

    gpupdate /target:user /force

### Computer Group Policy Verification

    gpresult /r /scope computer

### User Group Policy Verification

    gpresult /r /scope user

### Machine Inactivity Registry Verification

    reg query "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" /v InactivityTimeoutSecs

### Interactive Logon Registry Verification

    reg query "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" /v DontDisplayLastUserName

### Control Panel Access Testing

    control.exe

## Troubleshooting Summary

| Issue | Diagnostic Findings | Corrective Action | Result |
|---|---|---|---|
| Computer Group Policy update failure | Excessive clock discrepancy between workstation and domain controller | Corrected server time zone and clock, then resynchronized workstation | Resolved |
| Incorrect domain controller time zone | Server configured for Pacific Standard Time | Changed time zone to Eastern Standard Time | Corrected |
| Domain controller clock discrepancy | Server clock approximately three hours ahead of physical host | Manually corrected server clock | Resolved |
| User GPO not applied | GPO linked correctly but contained no configured user settings | Configured restriction under User Configuration | Resolved |
| Difficulty locating administrative policy | Navigating Computer Configuration instead of User Configuration | Located correct administrative template | Resolved |
| Control Panel remained restricted during rollback | Access was not immediately restored after selecting Disabled | Changed restriction to Not Configured | Access restored |

## Troubleshooting Methodology

Throughout this lab, a structured troubleshooting approach was followed:

1. Identify the reported problem.
2. Collect diagnostic information.
3. Review relevant system configurations.
4. Identify potential causes.
5. Implement targeted corrective actions.
6. Verify successful remediation.
7. Perform functional testing.
8. Document findings and results.

The troubleshooting process emphasized identifying the cause of a problem before making unnecessary configuration changes.

## Technical Skills Demonstrated

### Windows Administration

- Windows Server 2022 administration
- Windows 11 administration
- Windows Registry verification
- Administrative configuration management
- Standard user account testing

### Active Directory and Group Policy

- Group Policy Object creation
- Organizational Unit management
- GPO linking
- Computer-level policy configuration
- User-level policy configuration
- Security filtering verification
- Group Policy Results analysis
- Centralized administrative restrictions

### Security Administration

- Workstation inactivity security policies
- Interactive logon security configuration
- User access restriction enforcement
- Standard user permission verification
- Configuration rollback
- Access restoration

### Technical Troubleshooting

- Windows Time Service diagnostics
- Domain controller time synchronization
- Group Policy application troubleshooting
- Administrative template investigation
- PowerShell administration
- Command-line diagnostics
- Root cause investigation
- Functional verification
- Technical documentation

## Final Results

| Objective | Result |
|---|---|
| Create computer-level GPO | Completed |
| Link GPO to Workstations OU | Completed |
| Configure workstation security policies | Completed |
| Diagnose time synchronization failure | Completed |
| Correct domain controller clock | Completed |
| Resynchronize Windows 11 workstation | Completed |
| Verify computer GPO application | Completed |
| Verify registry security settings | Completed |
| Test automatic workstation locking | Completed |
| Create user-level GPO | Completed |
| Link GPO to Helpdesk OU | Completed |
| Troubleshoot user GPO application | Completed |
| Verify user GPO application | Completed |
| Test Control Panel restriction | Completed |
| Reverse administrative restriction | Completed |
| Verify restored Control Panel access | Completed |
| Document technical procedures | Completed |

## Screenshot Evidence

### Phase 1 – Group Policy Management and Workstation Security

#### 01 – Group Policy Management Console

![Group Policy Management Console](01-group-policy-management-console.png)

Initial access to Group Policy Management and verification of the Active Directory domain structure.

#### 02 – Workstation Security GPO Creation

![Workstation Security GPO Creation](02-workstation-security-gpo-creation.png)

Verification of the Workstation Security Policy linked to the Workstations Organizational Unit.

#### 03 – Workstation Inactivity Lock Policy Configuration

![Workstation Inactivity Lock Policy Configuration](03-workstation-inactivity-lock-policy-configuration.png)

Configuration of the machine inactivity limit to 300 seconds.

#### 04 – Workstation Interactive Logon Security Policy

![Workstation Interactive Logon Security Policy](04-workstation-interactive-logon-security-policy.png)

Configuration of the interactive logon policy to prevent display of the last signed-in user during applicable sign-in scenarios.

### Phase 2 – Group Policy Failure and Time Synchronization Diagnostics

#### 05 – Group Policy Time Synchronization Error

![Group Policy Time Synchronization Error](05-group-policy-time-synchronization-error.png)

Initial computer Group Policy update failure caused by a reported clock synchronization problem.

#### 06 – Windows 11 Time Synchronization Diagnostics

![Windows 11 Time Synchronization Diagnostics](06-windows11-time-synchronization-diagnostics.png)

Windows Time Service diagnostics identifying the configured domain controller time source and excessive root dispersion.

#### 07 – Domain Controller Time Offset Diagnostics

![Domain Controller Time Offset Diagnostics](07-domain-controller-time-offset-diagnostics.png)

Initial time offset measurements showing a discrepancy of approximately 10,791 seconds.

#### 08 – Domain Controller Date and Time Diagnostics

![Domain Controller Date and Time Diagnostics](08-domain-controller-date-and-time-diagnostics.png)

PowerShell diagnostics identifying the domain controller's original Pacific Standard Time configuration.

### Phase 3 – Time Synchronization Remediation

#### 09 – Domain Controller Time Zone Correction

![Domain Controller Time Zone Correction](09-domain-controller-time-zone-correction.png)

Correction of the domain controller time zone to Eastern Standard Time.

#### 10 – Domain Controller Clock Correction

![Domain Controller Clock Correction](10-domain-controller-clock-correction.png)

Manual correction and verification of the domain controller clock.

#### 11 – Windows 11 Time Resynchronization

![Windows 11 Time Resynchronization](11-windows11-time-resynchronization.png)

Successful execution of the Windows Time Service resynchronization command.

#### 12 – Domain Controller Time Offset After Correction

![Domain Controller Time Offset After Correction](12-domain-controller-time-offset-after-correction.png)

Verification that the time discrepancy was reduced from approximately 10,791 seconds to approximately seven seconds.

#### 13 – Successful Group Policy Update After Time Correction

![Group Policy Update After Time Correction](13-group-policy-update-after-time-correction.png)

Successful computer and user Group Policy updates following time synchronization remediation.

### Phase 4 – Computer Security Policy Verification

#### 14 – Workstation Security GPO Application Verification

![Workstation Security GPO Application Verification](14-workstation-security-gpo-application-verification.png)

Group Policy Results confirming successful application of Workstation Security Policy and Default Domain Policy.

#### 15 – Workstation Security Policy Registry Verification

![Workstation Security Policy Registry Verification](15-workstation-security-policy-registry-verification.png)

Registry verification confirming the configured inactivity timeout and interactive logon security settings.

#### 16 – Workstation Automatic Inactivity Lock

![Workstation Automatic Inactivity Lock](16-workstation-automatic-inactivity-lock.png)

Workstation lock screen captured following the inactivity policy functional test.

### Phase 5 – User Group Policy Configuration and Troubleshooting

#### 17 – Helpdesk User Restrictions GPO Creation

![Helpdesk User Restrictions GPO Creation](17-helpdesk-user-restrictions-gpo-creation.png)

Creation of the Helpdesk User Restrictions Group Policy Object.

#### 18 – Initial Helpdesk User Group Policy Update

![Helpdesk User Group Policy Update](18-helpdesk-user-group-policy-update.png)

Successful initial user policy refresh under Alex Morgan's standard domain account.

#### 19 – Helpdesk User GPO Application Failure

![Helpdesk User GPO Application Failure](19-helpdesk-user-gpo-application-failure.png)

Group Policy Results showing that no user-level GPO had been applied, requiring additional troubleshooting.

#### 20 – Helpdesk User GPO Configuration Correction

![Helpdesk User GPO Configuration Correction](20-helpdesk-user-gpo-configuration-correction.png)

Successful configuration of the Control Panel restriction under the correct User Configuration administrative template.

### Phase 6 – User Policy Verification and Enforcement

#### 21 – Successful Helpdesk User GPO Application

![Successful Helpdesk User GPO Application](21-helpdesk-user-gpo-successful-application.png)

Group Policy Results confirming successful application of Helpdesk User Restrictions.

#### 22 – Helpdesk Control Panel Access Denied

![Helpdesk Control Panel Access Denied](22-helpdesk-control-panel-access-denied.png)

Windows restriction message confirming successful enforcement of the Control Panel access restriction.

### Phase 7 – Policy Rollback and Access Restoration

#### 23 – Helpdesk Control Panel Restriction Removal

![Helpdesk Control Panel Restriction Removal](23-helpdesk-control-panel-restriction-removal.png)

Final administrative policy configuration showing Not Configured. This screenshot was captured after the original access restoration test to document the final configuration.

#### 24 – Helpdesk Control Panel Access Restored

![Helpdesk Control Panel Access Restored](24-helpdesk-control-panel-access-restored.png)

Successful restoration of Control Panel access under the standard domain user account.

## Lab Summary

Successfully implemented, configured, and tested centralized workstation security policies and user-level administrative restrictions within a Windows Server 2022 Active Directory domain environment.

Diagnosed and resolved a significant domain controller time synchronization problem that prevented successful computer Group Policy processing.

Reduced the measured clock discrepancy from approximately three hours to approximately seven seconds and verified successful computer Group Policy application.

Investigated and corrected a user Group Policy configuration failure, confirmed successful policy enforcement, and restored restricted user access through centralized configuration management.

This lab demonstrates practical enterprise IT support capabilities, including Windows administration, Active Directory management, Group Policy administration, security configuration, systematic troubleshooting, configuration rollback, and technical documentation.

## Environment Notes

- All configurations were performed within a simulated virtual lab environment.
- The domain controller clock was manually corrected to approximately match the physical host computer.
- The underlying cause of the original clock discrepancy was not independently established.
- The reason the Disabled policy setting did not immediately restore Control Panel access was not conclusively established.
- Changing the restriction to Not Configured was followed by successful restoration of Control Panel access.
- The final policy configuration screenshot was captured after the original access restoration test.
- The interactive logon policy was verified through the registry; its behavior across all sign-in scenarios was not independently tested.
- The documented results reflect the corrective actions and successful outcomes observed during the lab.

## Portfolio Completion

This project represents the final practical lab in my IT Support Home Labs portfolio.

The completed portfolio includes:

- Windows 11 Virtual Machine Setup
- Lab 01 – Windows Performance Diagnostics and Optimization
- Lab 02 – Windows User Account Management
- Lab 03 – Network Troubleshooting
- Lab 04 – Printer Troubleshooting
- Lab 05 – Windows Server 2022 Deployment and Configuration
- Lab 06 – Active Directory Administration
- Lab 07 – Group Policy Management

These projects demonstrate hands-on technical development across Windows troubleshooting, networking, account administration, enterprise infrastructure, Active Directory, and centralized security management.

## Disclaimer

This project was completed in a simulated home lab environment for educational and professional development purposes.

All accounts, systems, policies, and troubleshooting scenarios were created for technical training.

No production systems, confidential business information, or real customer data were used.
