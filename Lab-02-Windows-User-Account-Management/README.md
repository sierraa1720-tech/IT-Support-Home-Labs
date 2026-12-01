# Lab 2 — Windows User Account Management

## 1. Lab Overview

This hands-on lab focuses on managing local user accounts, configuring account permissions, and troubleshooting user access in a Windows 11 Pro environment.

The objective is to develop practical Windows administration skills commonly used in Tier 1 Help Desk and IT Support roles.

## 2. Simulated Help Desk Scenario

**Ticket ID:** HD-002

**Issue:** A new employee requires access to a Windows workstation.

**Department:** Human Resources

**Priority:** Medium

**Reported Problem:**

A new employee needs a local Windows account configured with appropriate permissions. The IT support technician must create the account, assign the correct account type, verify access, and ensure the employee does not receive unnecessary administrator privileges.

**Technician Assignment:**

- Create a local standard user account.
- Create and configure an administrator account.
- Review account types and permissions.
- Verify user access.
- Troubleshoot a simulated sign-in issue.
- Document corrective actions and resolution.

## 3. Lab Environment

| Component | Configuration |
|---|---|
| Virtualization Software | Oracle VirtualBox |
| Virtual Machine Name | WIN11HELPDESK |
| Guest Operating System | Windows 11 Pro |
| Virtual Memory | 6 GB |
| Virtual Processors | 2 |
| Virtual Disk | 80 GB |
| Administrator Account | LabAdmin |

## Built-in Windows Accounts Observed

During the Local Users and Groups inspection, several built-in Windows accounts were identified:

| Account | Purpose |
|---|---|
| Administrator | Built-in Windows administrator account |
| DefaultAccount | Windows-managed system account |
| Guest | Built-in guest account |
| WDAGUtilityAccount | Associated with Windows Defender Application Guard |

These accounts were inspected but left unchanged to avoid disrupting Windows system functionality and security.

## 4. Standard User Account Creation and Verification

Created a local Windows account named HR.TestUser for a simulated Human Resources employee.

The account was configured as a Standard User rather than an Administrator.

### Verification Results

- Successfully signed in as HR.TestUser.
- Verified the account type through Windows Settings.
- Attempted to open an elevated PowerShell session.
- Windows requested administrator credentials through User Account Control.
- Used LabAdmin credentials to authorize elevation.
- Verified the elevated session using `whoami`.
- Verified the standard user identity in a separate, non-elevated PowerShell session.

### Commands Used

```powershell
whoami
whoami /groups
```

### Outcome

Confirmed the distinction between a standard user session and an elevated administrator session. The standard account retained its identity while administrator credentials were required for the elevated operation.

## 5. Administrator Account Creation and Verification

Created a local account named IT.SupportAdmin and assigned it Administrator privileges.

### Verification Steps

- Signed in using IT.SupportAdmin.
- Executed the `whoami` command to verify account identity.
- Executed `net user IT.SupportAdmin` to inspect account information.
- Verified that the account was active.
- Confirmed membership in the local Administrators and Users groups.

### Outcome

Successfully created and verified a local administrator account using Windows Settings and PowerShell.

### Commands Used

```powershell
whoami
net user IT.SupportAdmin
```
## 6. Password Reset and User Access Verification

### Simulated Help Desk Issue

HR.TestUser reported being unable to access their workstation due to a forgotten password.

### Troubleshooting and Resolution

- Opened Computer Management.
- Navigated to Local Users and Groups.
- Located the HR.TestUser account.
- Used the Set Password option to assign a new password.
- Signed out of the administrator account.
- Signed in using HR.TestUser and the new password.
- Confirmed successful access to the Windows desktop.
  
## Password Reset

Initiated through Computer Management. The dialog closed without displaying a separate confirmation message. Successful subsequent sign-in verified that the account could authenticate.

### Outcome

Successfully reset the local user's password and verified that the employee could sign in using the updated credentials.

## 7. User Account Disablement and Restoration

### Simulated Help Desk Issue

An employee temporarily left the organization, and IT received a request to suspend workstation access.

### Troubleshooting and Resolution

- Opened Computer Management.
- Navigated to Local Users and Groups.
- Located the HR.TestUser account.
- Opened the account Properties.
- Selected the Account is disabled option.
- Applied the change to disable the account.
- Reopened the account Properties.
- Removed the disabled setting to restore access.
- Successfully signed in as HR.TestUser after re-enabling the account.

### Outcome

Successfully demonstrated how to disable and restore a local Windows user account without deleting the account or losing its configuration.
