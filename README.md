IT Help Desk & Active Directory Home Lab

## Project Overview
This project simulates an enterprise IT environment to develop practical skills in Windows Server administration, Active Directory, and help desk troubleshooting.

## Project Objectives
- Configure a virtual Windows Server environment.
- Install Active Directory Domain Services.
- Manage employee accounts and security permissions.
- Practice common IT support scenarios.
- Document technical issues and resolutions.

## Tools and Technologies
- Oracle VirtualBox
- Microsoft Windows Server
- Active Directory (planned)
- GitHub

## Phase 1: Virtual Machine Configuration

Created a virtual machine named DC01 with the following specifications:

- RAM: 8 GB
- CPU: 2 virtual processors
- Storage: 80 GB

![VM Configuration](screenshots/01-VM-Configuration.png)

## Phase 2: Windows Server Installation

Successfully installed Windows Server with Desktop Experience.

![Server Installation](screenshots/02-Server-Installation.png)

![Server Version](screenshots/03-Server-Version.png)

## Troubleshooting Experience

### Issue 1: Virtual Machine Black Screen
- Problem: The virtual machine displayed a black screen during startup.
- Troubleshooting: Checked virtualization, storage, boot settings, and ISO configuration.
- Resolution: Reconfigured the virtual machine with the Windows Server installation ISO and successfully booted the installer.

### Issue 2: Server Core Installation
- Problem: Windows Server displayed the SConfig command-line menu instead of a graphical desktop.
- Root Cause: Installed Server Core instead of Desktop Experience.
- Resolution: Reinstalled Windows Server with Desktop Experience.
- Verification: Successfully accessed the Server Manager dashboard.

## Project Status
- [x] VirtualBox installation
- [x] Virtual machine configuration
- [x] Windows Server installation
- [x] Initial troubleshooting
- [x] Server configuration
- [x] Active Directory installation
- [x] Employee account management
- [x] Help desk troubleshooting scenarios
- [x] VirtualBox UEFI black screen
- [x] TPM 2.0 and Secure Boot Installation requirements
- [x] Domain controller DHCP misconfiguration
- [x] Incorrect client DNS server
- [x] Active Directory error 1355
- [x] Window 11 Home-to-Pro Upgrade

_______________________________________________________________________________________________________________________________________________________________________________
### Help Desk Ticket #001 — Forgotten Password

| Field | Details |
|---|---|
| Employee | Alex Morgan |
| Department | IT |
| Workstation | PC01 |
| Category | Account Management |
| Priority | Medium |
| Status | Resolved |

**Issue:**  
The employee was unable to sign in because they forgot their domain account password.

**Resolution:**
1. Located the employee account in Active Directory Users and Computers.
2. Reset the employee's password.
3. Required the employee to change their password at the next logon.
4. Verified successful domain authentication on PC01 using Command Prompt.

**Outcome:**  
The employee successfully regained access to their workstation.

**Skills demonstrated:** Active Directory administration, password management, domain authentication, and Help Desk ticket documentation.

__________________________________________________________________________________________________________________________________________________________________________________________
## Help Desk Ticket #001 - Password Reset

**Employee:** Alex Morgan  
**Department:** IT  
**Workstation:** PC01  
**Status:** Resolved

### Issue
Employee forgot their Active Directory password and could not sign in.

### Resolution
- Located the employee in Active Directory Users and Computers.
- Reset the employee's password.
- Required a password change at the next logon.
- Verified successful domain authentication.

### Evidence

![Password Reset](screenshots/27-Employee-Password-Reset.png)

![Successful Employee Login](screenshots/28-Successful-Domain-User-Login.png)

### Skills Demonstrated
- Active Directory administration
- Password reset and account management
- Domain authentication
- Help Desk troubleshooting
- Technical documentation
_________________________________________________________________________________________________________________________________________________________________________________________________
## Help Desk Ticket #002 - Account Lockout and Unlock

**Employee:** Alex Morgan  
**Department:** IT  
**Workstation:** PC01  
**Category:** Account Management  
**Priority:** Medium  
**Status:** Resolved

### Issue
Employee was unable to sign in after exceeding the allowed number of incorrect password attempts.

### Investigation
- Configured a domain account lockout threshold of 5 invalid attempts.
- Configured a lockout duration of 15 minutes.
- Identified the locked account using PowerShell.

### Resolution
- Located the employee in Active Directory Users and Computers.
- Unlocked the employee's account.
- Verified the account lockout status using PowerShell.
- Confirmed successful employee login without resetting the password.

### Evidence

![Account Lockout Policy](screenshots/29-Account-Lockout-Policy.png)

![Employee Account Lockout](screenshots/30-Employee-Account-Lockout.png)

![Identify Locked Account](screenshots/31-Identify-Locked-Account.png)

![Employee Account Unlock](screenshots/32-Employee-Account-Unlock.png)

![Account Access Restored](screenshots/33-Account-Access-Restored.png)

### Skills Demonstrated
- Group Policy Management
- Active Directory administration
- Account lockout troubleshooting
- PowerShell administration
- Account security management
- Help Desk ticket documentation
_______________________________________________________________________________________________________________________________________________________________________________________________________
