# Active-Directory-IT-Support-Lab

## Project Overview

This project documents the design, deployment, administration, and troubleshooting of a simulated corporate IT environment for a fictional company called **TechCorp**.

The lab is built using Oracle VirtualBox and Windows Server 2022, with the goal of developing practical skills relevant to Level 1 IT Support, Service Desk, Desktop Support, and Junior Systems Administration roles.

The project is being developed in stages, with technical documentation, screenshots, and troubleshooting records added as each milestone is completed.

## Lab Environment

| Component | Technology |
|---|---|
| Virtualization | Oracle VirtualBox |
| Host Operating System | Windows 11 |
| Server Operating System | Windows Server 2022 Evaluation |
| Server Hostname | TECHCORP-DC01 |
| Server Memory | 4 GB |
| Virtual Processors | 2 |
| Virtual Storage | 50 GB |
| Initial Network | NAT |

## Project Progress

### Phase 1: Windows Server Deployment — Completed

- Created a Windows Server 2022 virtual machine.
- Configured virtual hardware and initial networking.
- Installed Windows Server 2022 with Desktop Experience.
- Configured local Administrator access.
- Renamed the server to `TECHCORP-DC01`.
- Investigated and resolved a VirtualBox boot failure sufficiently to complete installation.

### Phase 2: Network Configuration — Planned

- Configure an isolated virtual network.
- Assign a static IP address.
- Validate network connectivity.

### Phase 3: Active Directory & DNS — Planned

- Install Active Directory Domain Services.
- Configure DNS.
- Create a new Active Directory domain.
- Create and manage employee user accounts and security groups.

### Phase 4: IT Support Administration — Planned

- Join a Windows client to the domain.
- Practise password resets and account administration.
- Configure Group Policy.
- Manage shared folders and NTFS permissions.
- Simulate and document common IT support tickets.

## Troubleshooting Experience

During the initial deployment, VirtualBox encountered a critical error:

`VINF_EM_TRIPLE_FAULT`

I investigated the VirtualBox diagnostic log, reviewed virtual machine boot settings, adjusted the boot configuration, and successfully completed the Windows Server installation.

The exact underlying cause of the triple fault was not conclusively established.

## Skills Demonstrated

- Windows Server installation and initial configuration
- Virtual machine deployment and resource allocation
- VirtualBox networking and boot configuration
- Operating system installation troubleshooting
- Diagnostic log analysis
- Technical documentation

## Project Status

**In Progress — Phase 1 completed**

This repository will be updated as additional lab configurations, screenshots, and troubleshooting scenarios are completed.

*This is an independently developed educational home lab, not a production corporate environment.*

---

## Day 2 – Active Directory and DNS Deployment

### Objective

Deploy and configure Active Directory Domain Services (AD DS) and DNS to establish a centralised identity and network management environment for TechCorp.

### Environment Configuration

| Component | Configuration |
|---|---|
| Operating System | Windows Server 2022 Standard Evaluation |
| Hypervisor | Oracle VirtualBox |
| Domain Controller | TECHCORP-DC01 |
| Domain Name | ad.techcorp.test |
| NetBIOS Name | TECHCORP |
| Static IP Address | 192.168.100.10 |
| Subnet Mask | 255.255.255.0 |
| Forest Functional Level | Windows Server 2016 |
| Domain Functional Level | Windows Server 2016 |

### Tasks Completed

- Installed Active Directory Domain Services.
- Promoted Windows Server to a Domain Controller.
- Created a new Active Directory forest and domain.
- Configured DNS and static internal network addressing.
- Verified Active Directory Users and Computers.
- Troubleshot unwanted DNS records associated with the NAT network adapter.
- Verified internal and external DNS resolution.
- Verified LDAP service records and domain controller discovery.
- Created an Active Directory-integrated reverse lookup zone with secure dynamic updates.

### Troubleshooting and Resolution

**Issue:** The domain controller's DNS records contained multiple IP addresses associated with its internal and NAT network adapters.

**Potential impact:** Domain clients could resolve the domain controller to an IP address that was inaccessible from the internal network.

**Resolution:**

- Disabled DNS address registration on the NAT adapter.
- Configured the server's DNS client settings.
- Removed unwanted NAT-related A and AAAA records.
- Flushed the DNS resolver cache.
- Initiated DNS record re-registration.
- Verified that the domain and server hostname resolved to 192.168.100.10.

### Diagnostic Commands

- `ipconfig /all` — Inspect network configuration.
- `dcdiag /q` — Identify domain controller diagnostic errors.
- `dcdiag /test:dns /v` — Perform DNS diagnostics.
- `ipconfig /flushdns` — Clear the DNS resolver cache.
- `ipconfig /registerdns` — Initiate DNS record registration.
- `nltest /dsregdns` — Refresh domain controller DNS registration.
- `nltest /dsgetdc:ad.techcorp.test /force` — Verify domain controller discovery.
- `nslookup` — Verify DNS name resolution and service records.

### Implementation Evidence

1. [Domain Configuration](screenshots/day-02/01-domain-configuration.png)
2. [Prerequisite Checks](screenshots/day-02/02-prerequisites-check.png)
3. [Domain Controller Verification](screenshots/day-02/03-domain-controller.png)
4. [Active Directory Management](screenshots/day-02/04-active-directory.png)
5. [DNS Records Configuration](screenshots/day-02/05-dns-records.png)
6. [DNS Resolution Verification](screenshots/day-02/06-dns-verification.png)

### Known Limitations

- The NAT adapter uses DHCP, resulting in a DNS diagnostic warning.
- Reverse lookup zone creation is complete, but PTR record configuration and reverse resolution verification remain pending.
- Client-side domain connectivity will be validated in a subsequent lab.

### Skills Demonstrated

- Windows Server Administration
- Active Directory Domain Services
- DNS Administration and Troubleshooting
- TCP/IP Configuration
- Network Diagnostics
- Technical Documentation
- Infrastructure Troubleshooting

### Outcome

Successfully deployed the TechCorp Active Directory domain and verified core DNS functionality from the domain controller, establishing the foundation for centralised user management, workstation integration and enterprise IT support operations.
---

## Day 3 – Active Directory User and Group Management

### Objective

Simulate enterprise employee onboarding and identity management
using Active Directory organisational units, user accounts and
security groups.

### Environment

| Component | Configuration |
|---|---|
| Domain Controller | TECHCORP-DC01 |
| Domain | ad.techcorp.test |
| Operating System | Windows Server 2022 |
| Management Tool | Active Directory Users and Computers (ADUC) |

### Organisational Structure

- TechCorp
  - IT
  - HR
  - Finance
  - Sales

### Security Group Configuration

| Department | Security Group | Scope | Type |
|---|---|---|---|
| IT | SG_IT | Global | Security |
| HR | SG_HR | Global | Security |
| Finance | SG_Finance | Global | Security |
| Sales | SG_Sales | Global | Security |

### Tasks Completed

- Created a parent organisational unit named TechCorp.
- Created four departmental organisational units.
- Created employee domain user accounts.
- Configured temporary passwords for employee onboarding.
- Enabled password changes at the next user logon.
- Created department-specific security groups.
- Assigned employees to their respective security groups.
- Verified group membership using ADUC.
- Retained standard Domain Users membership.
- Practised group-based access management.

### Troubleshooting and Resolution

#### Issue 1: Password Policy Error

**Problem:** Active Directory rejected the password during
employee account creation because it did not meet the domain
password policy requirements.

**Resolution:**
- Entered a new password that satisfied the password policy.
- Retained the existing domain security policy.
- Successfully created the employee account.

**Lesson Learned:** Password policy requirements must be
followed during employee onboarding without weakening
existing security controls.

#### Issue 2: Security Group Self-Membership Error

**Problem:** An attempt was made to add a security group
as a member of itself.

**Error:** A group cannot be made a member of itself.

**Resolution:**
- Identified the incorrect group membership operation.
- Selected the employee account instead of the security group.
- Successfully added the employee to the appropriate group.
- Verified membership through the Member Of tab.

**Lesson Learned:** Understanding the difference between
Members and Member Of is essential for accurate Active
Directory administration.

### Implementation Evidence

1. [Organisational Units](screenshots/day-03/01-organisational-units.png)
2. [Password Policy Error](screenshots/day-03/02-password-policy-error.png)
3. [Users and Security Groups](screenshots/day-03/03-users-and-security-groups.png)
4. [Group Membership Verification](screenshots/day-03/04-group-membership-verification.png)

### Skills Demonstrated

- Active Directory Administration
- Organisational Unit Management
- Employee Account Provisioning
- User Onboarding
- Security Group Management
- Identity and Access Management (IAM)
- Role-Based Access Control Fundamentals
- Password Policy Troubleshooting
- Group Membership Troubleshooting
- Technical Documentation

### Outcome

Established a departmental identity management structure
within the TechCorp Active Directory environment.

Successfully practised employee account provisioning,
security group administration and membership verification,
providing a foundation for workstation integration,
Group Policy management and resource access control.

Client-side authentication and resource permissions will
be tested in subsequent lab sessions.
---

# Day 4 – Windows 11 Deployment and Active Directory Domain Join

## Objective

Deploy a Windows 11 Pro workstation, configure network connectivity, join the TechCorp Active Directory domain, and verify successful employee authentication in a simulated corporate IT environment.

## Environment Configuration

| Component | Configuration |
|---|---|
| Hypervisor | Oracle VirtualBox |
| Client OS | Windows 11 Pro |
| Client Hostname | TECHCORP-PC01 |
| Domain Controller | TECHCORP-DC01 |
| Server OS | Windows Server 2022 |
| Active Directory Domain | ad.techcorp.test |
| Internal Network | TechCorp-LAN |
| Client IP Address | 192.168.100.20 |
| Server IP Address | 192.168.100.10 |
| Subnet Mask | 255.255.255.0 |
| Preferred DNS Server | 192.168.100.10 |
| Local Administrator | LabAdmin |
| Test Domain User | TECHCORP\tim.david |

## Tasks Completed

### 1. Windows 11 Virtual Machine Deployment

- Created a dedicated Windows 11 virtual machine.
- Configured EFI, TPM 2.0 and virtual hardware resources.
- Configured NAT and internal network adapters.
- Installed Windows 11 Pro.
- Configured a local administrator account.
- Assigned the corporate workstation hostname TECHCORP-PC01.

### 2. Network and DNS Configuration

- Identified network adapters using MAC addresses and IP configuration.
- Configured a static IPv4 address on the internal network adapter.
- Assigned the Active Directory server as the preferred DNS server.
- Temporarily disabled the NAT adapter to prevent DNS conflicts during domain joining.
- Verified communication between the workstation and domain controller.

### 3. Active Directory Domain Join

- Verified domain controller availability using Windows diagnostic commands.
- Joined TECHCORP-PC01 to the ad.techcorp.test domain.
- Authenticated using domain administrator credentials.
- Restarted the workstation to apply domain membership.

### 4. Employee Authentication

- Successfully signed in using the domain account TECHCORP\tim.david.
- Verified the authenticated user identity using the whoami command.
- Confirmed workstation registration in Active Directory Users and Computers.
- Verified the workstation's fully qualified DNS name.

## Troubleshooting and Resolution

### Issue 1 – Windows 11 Installation Stuck at 75%

**Symptoms:**
- Installation progress stopped at 75%.
- Virtual machine became unresponsive during installation.

**Investigation:**
- Reviewed host resource utilisation using Task Manager.
- Examined VirtualBox logs and Windows Setup error logs.
- Identified host suspend/resume events and VM timing delays.

**Resolution:**
- Adjusted virtual machine resources.
- Temporarily disconnected the NAT network adapter.
- Removed incomplete installation partitions.
- Performed a clean Windows 11 installation.

**Result:**
Installation progressed to completion. The exact underlying cause was not conclusively established.

### Issue 2 – Black Screen After Installation

**Symptoms:**
- Black screen with a visible mouse cursor.
- Task Manager did not open.

**Resolution:**
- Powered off the virtual machine.
- Removed the Windows installation ISO from the virtual optical drive.
- Restarted the workstation from its virtual hard disk.

**Result:**
Windows successfully entered the initial setup environment and subsequently reached the desktop.

### Issue 3 – Network Connectivity and DNS Failure

**Symptoms:**
- Ping returned "General failure".
- DNS lookup returned "No response from server".
- Domain controller discovery returned ERROR_NO_SUCH_DOMAIN (1355).

**Root Cause:**
An incorrect static IPv4 address was assigned to the workstation.

Incorrect: 198.168.100.20

Correct: 192.168.100.20

The incorrect address placed the workstation on a different subnet from the domain controller.

**Resolution:**
- Reviewed the network configuration using ipconfig /all.
- Corrected the workstation's IPv4 address.
- Repeated connectivity, DNS and domain discovery tests.

**Result:**
- Successful ping with 0% packet loss.
- Average response time of 1 ms.
- Successful DNS resolution.
- Successful domain controller discovery.

### Issue 4 – Domain Join Authentication Failure

**Symptoms:**
Windows initially reported an incorrect username or password during domain joining.

**Resolution:**
Retried authentication using the full domain administrator username format:

Administrator@ad.techcorp.test

**Result:**
The workstation successfully joined the domain. The exact cause of the initial credential failure was not independently established.

## Diagnostic Commands

| Command | Purpose |
|---|---|
| ipconfig /all | Inspect network adapter and IP configuration |
| ping 192.168.100.10 | Verify connectivity to the domain controller |
| nslookup ad.techcorp.test | Verify DNS resolution |
| nltest /dsgetdc:ad.techcorp.test | Discover the Active Directory domain controller |
| whoami | Verify the authenticated user identity |
| ncpa.cpl | Access network adapter settings |
| sysdm.cpl | Access computer name and domain membership settings |

## Implementation Evidence

### Virtual Machine Configuration

![Windows 11 VM Configuration](screenshots/day-04/01-windows11-vm-configuration.png)

### Internal Network Configuration

![Internal Network Configuration](screenshots/day-04/02-internal-network-configuration.png)

### Windows 11 Pro Selection

![Windows 11 Pro Selection](screenshots/day-04/03-windows11-pro-selection.png)

### Successful Windows Installation

![Windows Installation Success](screenshots/day-04/04-windows11-installation-success.png)

### Windows 11 Desktop

![Windows 11 Desktop](screenshots/day-04/05-windows11-desktop.png)

### Static IP Configuration

![Client Static IP Configuration](screenshots/day-04/06-client-static-ip-configuration.png)

### Network and DNS Verification

![Network and DNS Verification](screenshots/day-04/07-network-and-dns-verification.png)

### Successful Domain Join

![Successful Domain Join](screenshots/day-04/08-successful-domain-join.png)

### Employee Login

![Employee Login Success](screenshots/day-04/09-employee-login-success.png)

### Domain Authentication Verification

![Domain Authentication Verification](screenshots/day-04/10-domain-authentication-verification.png)

### Active Directory Computer Registration

![Active Directory Computer Registration](screenshots/day-04/11-active-directory-computer-registration.png)

## Skills Demonstrated

- Windows 11 deployment and configuration
- Virtual machine administration
- Operating system installation troubleshooting
- Log analysis and boot recovery
- TCP/IP and static IP configuration
- DNS troubleshooting
- Active Directory domain joining
- Domain user authentication
- Computer account management
- Structured IT incident troubleshooting
- Technical documentation

## Known Limitations and Pending Maintenance

- The client NAT adapter remains temporarily disabled.
- Pending Windows updates will be addressed during future maintenance.
- The underlying cause of the initial installation freeze remains unconfirmed.
- Domain user identity was verified using whoami; the logon server variable was not separately captured.
- Group Policy enforcement and shared resource permissions will be implemented in subsequent lab stages.

## Outcome

Successfully deployed a Windows 11 Pro workstation and integrated it into the TechCorp Active Directory environment.

Verified network connectivity, DNS resolution, domain controller discovery, domain membership, employee authentication and computer registration.

The environment is now ready for practical IT Support scenarios, including password resets, account lockouts, Group Policy management and resource access administration.

**Day 4 Status: Completed**

---

# Day 5 – IT Support and Service Desk Operations

## Objective

Develop practical Level 1 IT Support skills by simulating common employee support requests, managing Active Directory accounts, troubleshooting authentication issues, and documenting incident resolutions.

## Environment Configuration

| Component | Configuration |
|---|---|
| Domain Controller | TECHCORP-DC01 |
| Client Workstation | TECHCORP-PC01 |
| Server OS | Windows Server 2022 |
| Client OS | Windows 11 Pro |
| Active Directory Domain | ad.techcorp.test |
| Administration Tool | Active Directory Users and Computers |
| Policy Management Tool | Group Policy Management |
| Test Employees | Tim David and John Smith |

## Tasks Completed

- Employee password reset.
- Forced password change at next logon.
- Domain password and account lockout policy inspection.
- Account lockout policy configuration.
- Account lockout simulation.
- Employee account unlocking procedure.
- Employee onboarding and security group membership.
- Employee account disabling.
- Service Desk incident documentation.

## Support Ticket #INC-001 – Forgotten Password

| Field | Details |
|---|---|
| Ticket ID | INC-001 |
| Employee | Tim David |
| Department | IT |
| Category | Account and Access Management |
| Priority | Medium (P3) |
| Status | Resolved |

### Issue Description

The employee reported being unable to access the workstation due to a forgotten password.

### Resolution

1. Located the employee account in Active Directory Users and Computers.
2. Simulated completion of employee identity verification.
3. Reset the employee password using a temporary password.
4. Enabled the requirement to change the password at next logon.
5. Signed in to the Windows 11 workstation using the temporary password.
6. Verified that Windows enforced the password change requirement.
7. Successfully changed the employee password.

### Outcome

The password reset and mandatory password change were successfully demonstrated.

### Evidence

![Password Reset Success](screenshots/day-05/01-password-reset-success.png)

![Password Change Required](screenshots/day-05/02-password-change-required.png)

![Password Change Success](screenshots/day-05/03-password-change-success.png)

## Support Ticket #INC-002 – Employee Account Lockout

| Field | Details |
|---|---|
| Ticket ID | INC-002 |
| Employee | Tim David |
| Department | IT |
| Category | Authentication and Account Access |
| Priority | Medium (P3) |
| Status | Resolved |

### Issue Description

The employee account became locked following repeated incorrect password attempts.

### Initial Policy Investigation

The existing domain password policy was inspected using:

    net accounts /domain

The investigation identified that the account lockout threshold was initially disabled.

### Account Lockout Policy Configuration

The Default Domain Policy was modified using Group Policy Management.

Policy location:

Computer Configuration
→ Policies
→ Windows Settings
→ Security Settings
→ Account Policies
→ Account Lockout Policy

| Policy | Previous Value | Configured Value |
|---|---|---|
| Account lockout threshold | Never | 5 invalid attempts |
| Account lockout duration | 30 minutes | 30 minutes |
| Reset account lockout counter | 30 minutes | 30 minutes |

The five-attempt threshold was selected specifically for the simulated lab environment.

### Policy Application and Verification

The following commands were executed on the domain controller:

    gpupdate /force
    net accounts /domain

Both Computer Policy and User Policy updates completed successfully.

The effective domain policy confirmed the new account lockout threshold.

### Account Lockout Simulation

- Attempted authentication using incorrect passwords on TECHCORP-PC01.
- Observed Windows authentication delays.
- Successfully triggered the domain account lockout.
- Confirmed the locked account status in Active Directory.

### Resolution

1. Located Tim David's account in Active Directory.
2. Opened the employee account properties.
3. Navigated to the Account tab.
4. Selected the Unlock account option.
5. Verified that the employee could subsequently access the Windows 11 workstation using the existing password.

### Outcome

Employee access was restored without requiring another password reset.

The account unlocking procedure was demonstrated. However, automatic expiry of the configured lockout duration cannot be independently excluded as a contributing factor to the restored access.

### Evidence

![Initial Account Lockout Policy](screenshots/day-05/04-account-lockout-policy.png)

![Account Lockout Policy Configuration](screenshots/day-05/05-account-lockout-policy-configuration.png)

![Account Lockout Policy Verification](screenshots/day-05/06-account-lockout-policy-verification.png)

![Employee Account Locked](screenshots/day-05/07-employee-account-locked.png)

![Active Directory Lockout Confirmation](screenshots/day-05/08-account-lockout-confirmation.png)

![Employee Access Restored](screenshots/day-05/09-account-unlock-success.png)

## Support Ticket #REQ-003 – Employee Onboarding

| Field | Details |
|---|---|
| Ticket ID | REQ-003 |
| Employee | John Smith |
| Department | Finance |
| Category | User Provisioning |
| Priority | Standard |
| Status | Completed |

### Implementation

- Reused an existing employee account in the Finance organisational unit.
- Applied the corporate user naming convention.
- Assigned department-based security group membership.
- Maintained standard domain user privileges.
- Avoided unnecessary administrative permissions.

### Account Configuration

| Component | Value |
|---|---|
| Employee | John Smith |
| Username | john.smith |
| Organisational Unit | TechCorp/Finance |
| Department Security Group | SG_Finance |
| Account Type | Standard domain user |

### Outcome

Demonstrated employee account provisioning and department-based group assignment.

Group membership completion was recorded based on the lab operator's confirmation.

### Evidence

![Employee Onboarding](screenshots/day-05/10-new-employee-onboarding.png)

## Support Ticket #REQ-004 – Employee Offboarding

| Field | Details |
|---|---|
| Ticket ID | REQ-004 |
| Employee | John Smith |
| Department | Finance |
| Category | User Deprovisioning |
| Priority | High |
| Status | Account Disabled |

### Issue Description

A simulated HR request was received to revoke access for an employee leaving the organisation.

### Resolution

1. Located John Smith's account in the Finance organisational unit.
2. Selected Disable Account in Active Directory Users and Computers.
3. Confirmed that the account was successfully disabled.
4. Retained the account instead of permanently deleting it.

### Security Considerations

- Prevent new domain authentication.
- Preserve account information for auditing.
- Support potential account recovery.
- Review and remove unnecessary security group memberships.
- Terminate existing sessions where required.
- Follow organisational data retention and offboarding procedures.

### Outcome

The employee account was successfully disabled.

Removal of Finance security group membership was identified as an additional offboarding action but was not independently verified.

### Evidence

![Employee Account Disabled](screenshots/day-05/12-employee-account-disabled.png)

## Diagnostic Commands

| Command | Purpose |
|---|---|
| net accounts /domain | Inspect domain password and lockout policies |
| gpupdate /force | Refresh Group Policy settings |
| gpmc.msc | Open Group Policy Management |
| dsa.msc | Open Active Directory Users and Computers |

## Troubleshooting – VirtualBox Startup Failure

### Symptoms

VirtualBox failed to launch and displayed a missing VCRUNTIME140.dll error.

### Investigation

The error indicated a missing Microsoft Visual C++ runtime dependency on the physical host.

### Recommended Resolution

- Install or repair the official Microsoft Visual C++ Redistributable.
- Restart the host computer if required.
- Verify VirtualBox functionality.
- Avoid downloading individual DLL files from untrusted websites.

### Outcome

VirtualBox functionality was restored, and the existing lab environment remained accessible.

The precise cause of the missing runtime file and the exact recovery action were not independently verified.

## Skills Demonstrated

- Level 1 IT Support operations
- Service Desk incident management
- Active Directory user administration
- Password reset and recovery
- Account lockout troubleshooting
- Account unlocking
- Group Policy configuration
- Employee onboarding and offboarding
- Identity and access management
- Security group administration
- Application dependency troubleshooting
- Technical documentation

## Known Limitations

- Support tickets and employee identities are simulated.
- Employee identity verification was assumed for training purposes.
- Manual unlocking could not be independently distinguished from automatic lockout expiry.
- Offboarding group membership removal was not independently verified.
- Existing session termination was not tested.
- Shared folder access permissions will be implemented in a later lab stage.

## Outcome

Successfully demonstrated common Level 1 IT Support responsibilities within a simulated enterprise Active Directory environment.

Completed practical exercises involving password resets, account lockout policies, authentication troubleshooting, account recovery, employee onboarding and account disabling.

Documented simulated support tickets with troubleshooting procedures, resolutions and implementation evidence.

**Day 5 Status: Completed**

---
---

# Day 6 – Group Policy Management and Enforcement

## Objective

Develop practical Windows system administration and IT Support skills by configuring, deploying, verifying and troubleshooting Group Policy Objects (GPOs) within an enterprise Active Directory environment.

## Environment Configuration

| Component | Configuration |
|---|---|
| Domain Controller | TECHCORP-DC01 |
| Client Workstation | TECHCORP-PC01 |
| Server OS | Windows Server 2022 |
| Client OS | Windows 11 Pro |
| Active Directory Domain | ad.techcorp.test |
| Target Organisational Unit | TechCorp/IT |
| Test Employee | Tim David |
| GPO Name | GPO_IT_User_Restrictions |
| Management Tool | Group Policy Management |

## Tasks Completed

- Created a dedicated Group Policy Object.
- Linked the GPO to the IT organisational unit.
- Configured user-based Control Panel restrictions.
- Configured password-protected screen saver policies.
- Refreshed Group Policy on the client workstation.
- Verified applied Group Policies.
- Tested Control Panel access restrictions.
- Tested automatic screen locking.
- Troubleshot an unresponsive virtual machine.
- Documented implementation evidence.

## Corporate Security Requirements

TechCorp management requested the following simulated security controls:

1. Restrict employee access to Control Panel and Windows Settings.
2. Automatically secure inactive employee sessions after five minutes.
3. Limit the initial policy deployment to the IT organisational unit.
4. Avoid unnecessary changes to the Default Domain Policy.

## Group Policy Object Creation

Created the following Group Policy Object using Group Policy Management:

    GPO_IT_User_Restrictions

### GPO Configuration

| Setting | Value |
|---|---|
| Linked OU | TechCorp/IT |
| Link Enabled | Yes |
| GPO Status | Enabled |
| Enforced | No |
| Configuration Type | User Configuration |

The policy was linked to the IT OU rather than the entire domain to limit the impact of the test configuration.

## Policy 1 – Control Panel Restrictions

### Purpose

Prevent targeted employees from accessing Control Panel and Windows Settings.

### Policy Location

User Configuration
→ Policies
→ Administrative Templates
→ Control Panel

### Configuration

| Policy | State |
|---|---|
| Prohibit access to Control Panel and PC settings | Enabled |

### Verification

The policy was tested on TECHCORP-PC01 while signed in as Tim David.

The following command was executed:

    control

Windows displayed the following restriction message:

"This operation has been cancelled due to restrictions in effect on this computer. Please contact your system administrator."

### Result

Control Panel access was successfully blocked, confirming policy enforcement on the client workstation.

## Policy 2 – Automatic Screen Locking

### Purpose

Reduce the risk of unauthorised access to unattended employee workstations.

### Policy Location

User Configuration
→ Policies
→ Administrative Templates
→ Control Panel
→ Personalization

### Intended Configuration

| Policy | Configuration |
|---|---|
| Enable screen saver | Enabled |
| Password protect the screen saver | Enabled |
| Screen saver timeout | Enabled – 300 seconds |
| Force specific screen saver | Enabled – scrnsave.scr |

The blank Windows screen saver and five-minute inactivity timeout were selected for this lab exercise.

All four policy settings were confirmed as enabled in Group Policy Management Editor.

### Verification

- Left the employee workstation inactive.
- Encountered an unresponsive virtual machine during the initial test.
- Recovered the workstation through a controlled restart.
- Repeated the screen locking test.
- Observed the Windows lock screen.

### Result

The Windows lock screen was observed following the recovery and retest.

The screenshot confirms the lock screen was displayed, but the exact inactivity duration and password requirement were not independently verified.

## Group Policy Application and Verification

The following commands were used on the Windows 11 client workstation:

    gpupdate /force

    gpresult /r /scope user

### Verification Results

| Component | Result |
|---|---|
| Target User | Tim David |
| User OU | TechCorp/IT |
| Domain | TECHCORP |
| Policy Source | TECHCORP-DC01.ad.techcorp.test |
| Applied GPO | GPO_IT_User_Restrictions |
| Local Group Policy | Not Applied – Empty |
| Control Panel Restriction | Successfully Verified |

The gpresult output confirmed that the newly created GPO was successfully applied to the intended employee account.

## Group Policy Scope

The GPO was linked to the IT organisational unit.

Expected policy scope:

| Department | Targeted by This GPO |
|---|---|
| IT | Yes |
| Finance | No |
| HR | No |
| Sales | No |
| Security | No |

The policy targets user accounts according to their organisational unit location, subject to applicable security filtering and policy processing rules.

Membership in SG_IT alone does not determine whether this GPO applies.

Other department accounts were not tested.

## Troubleshooting – VirtualBox Client Freeze

### Issue Description

TECHCORP-PC01 became unresponsive during the automatic screen locking test.

### Symptoms

- Windows desktop remained visible.
- Mouse and keyboard interaction became unresponsive.
- The virtual machine did not recover following the attempted keyboard intervention.

### Troubleshooting Procedure

1. Attempted to restore keyboard and mouse responsiveness.
2. Attempted to access the Windows security screen.
3. Identified that the workstation remained unresponsive.
4. Powered off the affected client virtual machine.
5. Restarted TECHCORP-PC01.
6. Repeated the screen locking test.
7. Observed the Windows lock screen.

### Resolution

The client virtual machine was restarted, allowing the lab exercise to continue.

### Root Cause

The precise cause of the virtual machine freeze was not established.

A relationship between the screen saver configuration and the virtual machine freeze could not be confirmed.

No additional Group Policy changes were required during recovery.

## Diagnostic Commands

| Command | Purpose |
|---|---|
| gpmc.msc | Open Group Policy Management |
| gpupdate /force | Refresh Group Policy settings |
| gpresult /r /scope user | Display applied user Group Policies |
| control | Test Control Panel accessibility |

## Implementation Evidence

### Group Policy Creation

![Group Policy Creation](screenshots/day-06/01-group-policy-creation.png)

### Control Panel Restriction Configuration

![Control Panel Restriction](screenshots/day-06/02-control-panel-restriction.png)

### Automatic Screen Lock Configuration

![Automatic Screen Lock Policy](screenshots/day-06/03-automatic-screen-lock-policy.png)

### Group Policy Verification

![Group Policy Verification](screenshots/day-06/04-group-policy-verification.png)

### Control Panel Access Denied

![Control Panel Access Denied](screenshots/day-06/05-control-panel-access-denied.png)

### Windows Lock Screen Verification

![Automatic Screen Lock Verification](screenshots/day-06/06-automatic-screen-lock-verification.png)

## Skills Demonstrated

- Group Policy Management
- Group Policy Object creation and deployment
- Organisational unit-based policy targeting
- User Configuration administration
- Windows endpoint security configuration
- Centralised access restrictions
- Password-protected screen saver configuration
- Group Policy troubleshooting
- Command-line policy diagnostics
- Virtual machine troubleshooting
- Technical documentation

## Known Limitations

- The IT OU was selected as a controlled test environment.
- Policy behaviour was tested using Tim David's account.
- Policy isolation across other departments was not independently tested.
- The exact five-minute screen lock duration was not independently verified.
- Password authentication following automatic screen locking was not independently verified.
- The root cause of the virtual machine freeze remains unknown.
- Control Panel restrictions do not replace administrative privilege management.

## Outcome

Successfully created and deployed a dedicated Group Policy Object within a simulated enterprise Active Directory environment.

Verified Group Policy application and Control Panel access restrictions on a domain-joined Windows 11 workstation.

Configured automatic screen locking policies, observed the Windows lock screen and documented the limitations encountered during testing.

Demonstrated practical Group Policy administration, endpoint security configuration and troubleshooting skills relevant to IT Support and Service Desk roles.

**Day 6 Status: Completed**

---
---

## Day 7 – Shared Folders, NTFS Permissions and Network Drive Mapping

### Objective

Implement secure departmental file sharing using Windows Server 2022, Active Directory security groups, SMB share permissions and NTFS permissions. Validate authorised and unauthorised access from a domain-joined Windows 11 workstation.

### Environment Configuration

| Component | Configuration |
|---|---|
| Domain Controller | TECHCORP-DC01 |
| Client Workstation | TECHCORP-PC01 |
| Domain | ad.techcorp.test |
| Server IP Address | 192.168.100.10 |
| Client IP Address | 192.168.100.20 |
| Server OS | Windows Server 2022 |
| Client OS | Windows 11 Pro |
| Shared Folder Location | C:\Techcorp_Shares |
| File Sharing Protocol | SMB |
| Test User | Tim David |
| Mapped Network Drive | I: |

### 1. Departmental Folder Creation

Created a central directory on Windows Server to organise departmental resources.

```text
C:\Techcorp_Shares
├── Finance
├── HR
├── IT
├── Sales
└── Security
```

Each department was assigned a separate folder to support controlled access to organisational resources.

### 2. Share Permission Configuration

Configured departmental network shares using Advanced Sharing.

The intended permission configuration included:

- Removed the default Everyone permission.
- Assigned Change and Read permissions to departmental security groups.
- Retained Full Control for Administrators.
- Avoided unnecessary explicit Deny permissions.

### 3. NTFS Permission Configuration

Configured folder-level access control using Advanced Security Settings.

- Disabled permission inheritance.
- Converted inherited permissions into explicit permissions.
- Removed unnecessary Users and CREATOR OWNER entries.
- Retained SYSTEM and Administrators with Full Control.
- Assigned Modify permissions to departmental security groups.
- Applied permissions to folders, subfolders and files.

### Departmental Permission Matrix

| Department | Security Group | Intended Share Permissions | NTFS Permissions |
|---|---|---|---|
| IT | SG_IT | Change and Read | Modify |
| Finance | SG_Finance | Change and Read | Modify |
| HR | SG_HR | Change and Read | Modify |
| Sales | SG_Sales | Change and Read | Modify |
| Security | SG_Security | Change and Read | Modify |

This configuration supports group-based access control and the principle of least privilege.

### 4. Network Drive Mapping

Successfully mapped the IT departmental shared folder on the domain-joined Windows 11 workstation.

- **Network Path:** `\\TECHCORP-DC01\IT`
- **Drive Letter:** I:
- **Authentication:** Existing domain user credentials
- **Reconnect at Sign-in:** Enabled as instructed

The mapped network drive was successfully displayed under Network Locations in File Explorer.

### 5. Authorised Access Testing

**Scenario:** An IT employee requires access to departmental files.

**Test User:** Tim David

**Procedure:**

1. Accessed the mapped IT network drive.
2. Created a text document named `IT_Access_Test.txt`.
3. Entered test content into the document.
4. Saved the document successfully.
5. Verified the file was present on the network drive.

**Result:** Successful.

The test demonstrated effective file creation and write access through the combined share and NTFS permissions.

### 6. Unauthorised Access Testing

**Scenario:** An IT employee attempts to access Finance departmental resources.

**Network Path:** `\\TECHCORP-DC01\Finance`

**Observed Error:**

> Windows cannot access \\TECHCORP-DC01\Finance.
> You do not have permission to access this folder.

**Result:** Access denied as expected.

This demonstrated departmental access isolation and effective access restrictions.

### Access Testing Summary

| Test | Expected Result | Actual Result | Status |
|---|---|---|---|
| Map IT network drive | Allowed | Allowed | Passed |
| Access IT shared folder | Allowed | Allowed | Passed |
| Create text document | Allowed | Allowed | Passed |
| Save file contents | Allowed | Allowed | Passed |
| Access Finance shared folder | Denied | Denied | Passed |

### 7. Security Concepts Implemented

- Principle of least privilege
- Group-based access control
- Departmental resource isolation
- NTFS access control lists
- Permission inheritance management
- SMB share permissions
- Domain-based authentication

When accessing files over a network, effective access is determined by the combination of share and NTFS permissions. Both permission layers must allow the requested operation.

### 8. Implementation Evidence

| Screenshot | Description |
|---|---|
| [01 – Departmental Folder Creation](screenshots/day-07/01-departmental-folder-creation.png) | Creation of five departmental folders |
| [02 – IT Share Permissions](screenshots/day-07/02-it-share-permissions.png) | Group-based share permission configuration |
| [03 – IT NTFS Permissions](screenshots/day-07/03-it-ntfs-permissions.png) | IT folder access control |
| [04 – Finance NTFS Permissions](screenshots/day-07/04-finance-ntfs-permissions.png) | Finance folder access control |
| [05 – HR NTFS Permissions](screenshots/day-07/05-hr-ntfs-permissions.png) | HR folder access control |
| [06 – Sales NTFS Permissions](screenshots/day-07/06-sales-ntfs-permissions.png) | Sales folder access control |
| [07 – Security NTFS Permissions](screenshots/day-07/07-security-ntfs-permissions.png) | Security folder access control |
| [08 – Network Drive Mapping](screenshots/day-07/08-it-network-drive-mapping.png) | Successfully mapped IT network drive |
| [09 – Authorised File Access](screenshots/day-07/09-authorised-file-access.png) | Successful file creation and write access |
| [10 – Unauthorised Access Denied](screenshots/day-07/10-unauthorised-access-denied.png) | Restricted access to the Finance folder |

### 9. Skills Demonstrated

- Windows Server file sharing administration
- Active Directory security group management
- SMB and NTFS permission configuration
- Network drive mapping
- Access control verification
- File permission troubleshooting
- Enterprise IT support operations
- Technical documentation

### 10. Known Limitations

- Client-side access testing was limited to successful IT access and denied Finance access.
- Individual employee access across all departments was not tested.
- Network drive mapping was performed manually rather than through Group Policy.
- Individual share permission entries for every department were not independently verified.
- The test user identity was assumed from the existing login session.
- File sharing was hosted on the domain controller for home-lab purposes. Production environments typically use a separate file server.

### Outcome

Successfully implemented departmental file sharing and demonstrated secure access to network resources within an Active Directory environment.

Validated authorised file creation and write access while preventing unauthorised access to another department's shared resources.

**Day 7 Status: Completed.**

---
