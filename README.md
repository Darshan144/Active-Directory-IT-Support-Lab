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
