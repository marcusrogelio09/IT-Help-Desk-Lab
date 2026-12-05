# IT Help Desk & Active Directory Home Lab

## Project Overview

Designed and implemented a virtual enterprise IT environment to develop hands-on experience in IT support, Windows Server administration, Active Directory, network troubleshooting, and endpoint management.

The lab simulates a company with four departments, eight employee accounts, department-specific security groups, and centralized Group Policy management.

## Table of Contents

- [Technologies Used](#technologies-used)
- [Lab Environment](#lab-environment)
- [Network Architecture](#network-architecture)
- [Help Desk Scenarios](#help-desk-scenarios)
- [Infrastructure Setup](#phase-1-virtual-machine-configuration)
- [Troubleshooting Experience](#troubleshooting-experience)
- [Ticket 001 - Password Reset](#help-desk-ticket-001---password-reset)
- [Ticket 002 - Account Lockout](#help-desk-ticket-002---account-lockout-and-unlock)
- [Ticket 003 - Disabled Account](#help-desk-ticket-003---disabled-account-troubleshooting)
- [Ticket 004 - Shared Folder Access](#help-desk-ticket-004---shared-folder-access-troubleshooting)
- [Ticket 005 - Network Drive Mapping](#help-desk-ticket-005---automatic-network-drive-mapping)
- [Ticket 006 - Group Policy Restrictions](#help-desk-ticket-006---group-policy-restrictions)

## Technologies Used

- Oracle VirtualBox
- Windows Server
- Windows 11 Pro
- Active Directory Domain Services (AD DS)
- DNS
- Group Policy Management
- PowerShell
- SMB File Sharing
- NTFS Permissions
- TCP/IP Networking

## Lab Environment

| Component | Configuration |
|---|---|
| Domain Controller | DC01 |
| Client Workstation | PC01 |
| Domain | itlab.test |
| Network | 192.168.100.0/24 |
| Server IP | 192.168.100.10 |
| Client IP | 192.168.100.20 |
| Departments | IT, HR, Finance, Sales |
| Employee Accounts | 8 |
| Security Groups | 4 |
## Network Architecture

```mermaid
flowchart TD
    A["Host Computer - VirtualBox"] --> B["IT-Lab-Network - 192.168.100.0/24"]
    B --> C["DC01 - Windows Server<br/>192.168.100.10<br/>AD DS, DNS, GPO, SMB"]
    B --> D["PC01 - Windows 11 Pro<br/>192.168.100.20"]
    C --> E["Active Directory - itlab.test"]
    E --> F["Company OU"]
    F --> G["IT - IT_Users"]
    F --> H["HR - HR_Users"]
    F --> I["Finance - Finance_Users"]
    F --> J["Sales - Sales_Users"]
```


## Help Desk Scenarios

| Ticket | Scenario | Status |
|---|---|---|
| #001 | Employee Password Reset | Resolved |
| #002 | Account Lockout and Unlock | Resolved |
| #003 | Disabled Account Troubleshooting | Resolved |
| #004 | Shared Folder Access Troubleshooting | Resolved |
| #005 | Automatic Network Drive Mapping | Resolved |
| #006 | Group Policy Restrictions | Resolved |

## Project Objectives

- Build and administer an Active Directory environment.
- Simulate real-world Help Desk incidents.
- Diagnose authentication and network access issues.
- Implement role-based access control.
- Automate resource deployment using Group Policy.
- Document troubleshooting procedures and resolutions.
  _______________________________________________________________________________________________________________________________________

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
## Phase 3: Server and Network Configuration

Configured the domain controller with a static IP address and a dedicated VirtualBox NAT Network.

- Server hostname: DC01
- Network name: IT-Lab-Network
- IP address: 192.168.100.10
- Subnet mask: 255.255.255.0
- Default gateway: 192.168.100.1
- DNS server: 192.168.100.10

### Evidence

![Server Rename](screenshots/04-Server-Rename.png)

![Initial Network Configuration](screenshots/05-Network-Before-Configuration.png)

![NAT Network Configuration](screenshots/06-NAT-Network-Configuration.png)

![Static IP Configuration](screenshots/07-Static-IP-Configuration.png)

![Network Connectivity Test](screenshots/08-Network-Connectivity-Test.png)

## Phase 4: Active Directory and DNS Installation

Installed Active Directory Domain Services and promoted DC01 to a domain controller.

- Created a new Active Directory forest.
- Configured the domain as itlab.test.
- Configured the NetBIOS domain name as ITLAB.
- Installed and configured DNS services.
- Verified Active Directory functionality.

### Evidence

![AD DS Installation](screenshots/09-ADDS-Installation.png)

![Forest Configuration](screenshots/10-Forest-Configuration.png)

![Domain Controller Options](screenshots/11-Domain-Controller-Options.png)

![AD Configuration Verification](screenshots/12-AD-Configuration-Verification.png)

![Active Directory Verification](screenshots/13-Active-Directory-Verification.png)

## Phase 5: Organizational Units and User Accounts

Created a simulated enterprise organizational structure within Active Directory.

| Department | Employees |
|---|---|
| IT | Alex Morgan, Daniel Kim |
| HR | Sarah Chen, Emily Park |
| Finance | James Lee, Olivia Tan |
| Sales | Michael Wong, Jessica Lin |

- Created a parent organizational unit named Company.
- Created four departmental organizational units.
- Created eight fictional employee accounts.
- Required employees to change their passwords at their next login.

### Evidence

![Organizational Units](screenshots/14-Organizational-Units.png)

![Employee Account Creation](screenshots/15-Employee-Account-Creation.png)

![HR User Accounts](screenshots/16-HR-User-Accounts.png)

![Finance User Accounts](screenshots/17-Finance-User-Accounts.png)

![Sales User Accounts](screenshots/18-Sales-User-Accounts.png)

## Phase 6: Security Group Configuration

Created four Global Security groups to support department-based access management.

- IT_Users
- HR_Users
- Finance_Users
- Sales_Users

These groups were used to manage resource permissions and Group Policy targeting.

### Evidence

![Security Group Membership](screenshots/19-Security-Group-Membership.png)

## Phase 7: Windows 11 Client Configuration

Created a Windows 11 Pro virtual workstation to simulate an employee computer.

| Component | Configuration |
|---|---|
| Hostname | PC01 |
| Operating System | Windows 11 Pro |
| RAM | 8 GB |
| CPU | 2 virtual processors |
| Storage | 80 GB |
| IP Address | 192.168.100.20 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.100.1 |
| DNS Server | 192.168.100.10 |

### Evidence

![Client VM Configuration](screenshots/20-Client-VM-Configuration.png)

![Windows 11 Installation](screenshots/21-Windows11-Installation.png)

![Windows 11 Verification](screenshots/22-Windows11-Installation-Verification.png)

![Client Computer Rename](screenshots/23-Client-Computer-Rename.png)

![Client Static IP Configuration](screenshots/24-Client-Static-IP-Configuration.png)

## Phase 8: Active Directory Domain Join

Connected PC01 to the Active Directory domain.

- Verified network connectivity between PC01 and DC01.
- Configured the client to use the domain controller as its DNS server.
- Troubleshot DNS and domain discovery issues.
- Successfully joined PC01 to the itlab.test domain.
- Prepared the workstation for simulated Help Desk incidents.

### Evidence

![Client Network Connectivity Test](screenshots/25-Client-Network-Connectivity-Test.png)

![Successful Domain Join](screenshots/26-Successful-Domain-Join.png)

---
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

## Help Desk Ticket #003 - Disabled Account Troubleshooting

**Employee:** Emily Park  
**Department:** HR  
**Workstation:** PC01  
**Category:** Account Management  
**Priority:** Medium  
**Status:** Resolved

### Issue
Employee was unable to sign in to the domain workstation because her Active Directory account was disabled.

### Investigation
- Reproduced the employee's login error on PC01.
- Investigated the account using PowerShell.
- Confirmed that the account was disabled rather than locked out.

### Resolution
- Located the employee in Active Directory Users and Computers.
- Re-enabled the account as part of an authorized lab simulation.
- Verified the account status using PowerShell.
- Confirmed successful domain login using the whoami command.

### Evidence

![Employee Account Disabled](screenshots/34-Employee-Account-Disabled.png)

![Disabled Account Login Error](screenshots/35-Disabled-Account-Login-Error.png)

![Disabled Account Diagnosis](screenshots/36-Disabled-Account-Diagnosis.png)

![Employee Account Enabled](screenshots/37-Employee-Account-Enabled.png)

![Enabled Account Verification](screenshots/38-Enabled-Account-Verification.png)

![Employee Login Restored](screenshots/39-Employee-Login-Restored.png)

### Skills Demonstrated
- Active Directory user account management
- PowerShell troubleshooting
- Account status verification
- Domain authentication troubleshooting
- Access restoration
- Help Desk ticket documentation
________________________________________________________________________________________________________________________________________________________________
## Help Desk Ticket #004 - Shared Folder Access Troubleshooting

**Employee:** Emily Park  
**Department:** HR  
**Workstation:** PC01  
**Category:** File Access and Permissions  
**Priority:** Medium  
**Status:** Resolved

### Issue
Employee was unable to access the HR network shared folder despite having a valid domain account.

### Investigation
- Verified network connectivity between PC01 and DC01.
- Tested SMB connectivity over TCP port 445.
- Verified the HR share configuration using Get-SmbShare.
- Reviewed SMB permissions using Get-SmbShareAccess.
- Investigated employee security group membership using PowerShell.

### Root Cause
The employee was missing membership in the HR_Users Active Directory security group required to access the HR shared folder.

### Resolution
- Added Emily Park to the HR_Users security group.
- Verified the updated group membership using PowerShell.
- Refreshed the employee's security token by signing out and signing back in.
- Successfully restored access to the HR network share.
- Verified authorized read and write access.
- Confirmed unauthorized access was blocked.

### Evidence

![Department Shared Folders](screenshots/40-Department-Shared-Folders.png)

![HR Share Permissions](screenshots/41-HR-Share-Permissions.png)

![HR NTFS Permissions](screenshots/42-HR-NTFS-Permissions.png)

![Missing Group Membership](screenshots/43-HR-Missing-Group-Membership.png)

![Group Membership Restored](screenshots/44-HR-Group-Membership-Restored.png)

![Authorized Access](screenshots/45-HR-Authorized-Access.png)

![Unauthorized Access Denied](screenshots/46-HR-Unauthorized-Access-Denied.png)

### Skills Demonstrated
- SMB file sharing
- NTFS permissions
- Role-based access control (RBAC)
- Active Directory security groups
- Network connectivity troubleshooting
- PowerShell diagnostics
- Principle of least privilege
- Root cause analysis
- Help Desk incident resolution
_______________________________________________________________________________________________________________________________________________________________________________________________________
## Help Desk Ticket #005 - Automatic Network Drive Mapping

**Employee:** Emily Park  
**Department:** HR  
**Workstation:** PC01  
**Category:** Group Policy and Resource Access  
**Priority:** Medium  
**Status:** Resolved

### Issue
HR employees needed automatic access to their department's shared folder without manually entering the network path.

### Implementation
- Created a Group Policy Object named HR - Network Drive Mappings.
- Linked the GPO to the HR organizational unit.
- Configured Group Policy Preferences for automatic drive mapping.
- Assigned drive letter H: to the HR network share.
- Configured the Replace action and automatic removal when the policy no longer applies.
- Configured item-level targeting using the HR_Users security group.

### Verification
- Refreshed Group Policy using gpupdate /force.
- Confirmed automatic H: drive mapping for Emily Park.
- Verified the network share connection using net use.
- Verified applied Group Policy using gpresult /r /scope user.
- Confirmed that Alex Morgan from IT did not receive the HR network drive.

### Evidence

![HR Drive Mapping GPO](screenshots/47-HR-Drive-Mapping-GPO.png)

![Drive Mapping Configuration](screenshots/48-HR-Drive-Mapping-Configuration.png)

![Item-Level Targeting](screenshots/49-HR-Drive-Mapping-Targeting.png)

![HR Network Drive Mapped](screenshots/50-HR-Network-Drive-Mapped.png)

![Network Drive Verification](screenshots/51-Network-Drive-Verification.png)

![Group Policy Verification](screenshots/52-HR-Group-Policy-Verification.png)

![Unauthorized Drive Mapping Test](screenshots/53-Unauthorized-Drive-Mapping-Test.png)

### Skills Demonstrated
- Group Policy Management
- Group Policy Preferences
- Automatic network drive mapping
- Item-level targeting
- Organizational unit management
- Security group-based resource deployment
- Group Policy troubleshooting
- Resource access automation
_______________________________________________________________________________________________________________________________________________________________________________________________________
## Help Desk Ticket #006 - Group Policy Restrictions

**Employees:** Emily Park and Alex Morgan  
**Departments:** HR and IT  
**Workstation:** PC01  
**Category:** Group Policy and Endpoint Security  
**Priority:** Medium  
**Status:** Resolved

### Issue
The organization required restrictions on Control Panel and Windows Settings for non-IT employees while allowing IT personnel to retain access for troubleshooting.

### Implementation
- Created a GPO named Company - Control Panel Restrictions.
- Linked the GPO to the Company organizational unit.
- Enabled Prohibit access to Control Panel and PC settings.
- Configured security filtering for HR_Users, Finance_Users, and Sales_Users.
- Preserved read-only GPO permissions for Authenticated Users.
- Excluded IT_Users from policy application.

### Verification
- Refreshed Group Policy using gpupdate /force.
- Verified that Emily Park was restricted from accessing Control Panel and Windows Settings.
- Confirmed that Alex Morgan retained access to both applications.
- Used gpresult /r /scope user to verify policy application.
- Confirmed that the restriction policy was filtered out for Alex Morgan with Denied (Security).

### Evidence

![Control Panel Restrictions GPO](screenshots/54-Control-Panel-Restrictions-GPO.png)

![Control Panel Restriction Policy](screenshots/55-Control-Panel-Restriction-Policy.png)

![Security Filtering](screenshots/56-Control-Panel-Security-Filtering.png)

![GPO Delegation](screenshots/57-Control-Panel-GPO-Delegation.png)

![HR Control Panel Access Denied](screenshots/58-HR-Control-Panel-Access-Denied.png)

![HR Policy Verification](screenshots/59-HR-Restriction-Policy-Verification.png)

![IT Control Panel Access Allowed](screenshots/60-IT-Control-Panel-Access-Allowed.png)

![IT Windows Settings Access Allowed](screenshots/61-IT-Windows-Settings-Access-Allowed.png)

![IT Restriction Exclusion Verification](screenshots/62-IT-Restriction-Exclusion-Verification.png)

### Skills Demonstrated
- Group Policy administration
- GPO security filtering
- GPO delegation
- Endpoint security management
- Role-based access control
- Group Policy troubleshooting
- Policy application verification
- Principle of least privilege

### Testing Scope
The policy was configured for HR, Finance, and Sales.
Functional testing was performed using HR and IT employee accounts.
______________________________________________________________________________________________________________________________________________________________________________________________________________________
