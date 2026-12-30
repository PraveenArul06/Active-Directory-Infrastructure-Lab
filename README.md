# Active Directory Infrastructure Lab

## Project Overview

This project involved designing, deploying, and configuring a Windows Server 2022 Active Directory environment using VMware Workstation Pro.

The lab simulates a small business network with a centralized domain controller and two domain-joined Windows client machines.

The environment includes Active Directory Domain Services (AD DS), DNS, DHCP, Organizational Units (OUs), security groups, Group Policy, and client integration.

The objective was to gain practical experience deploying and administering a Windows domain environment while developing foundational systems administration and network troubleshooting skills.

## Technologies Used

| Technology | Purpose |
|---|---|
| VMware Workstation Pro | Virtual machine hosting and network configuration |
| Windows Server 2022 | Server operating system |
| Active Directory Domain Services | Centralized domain and account management |
| DNS | Domain and hostname resolution |
| DHCP | Automatic client IP address assignment |
| Group Policy Management | Centralized policy management |
| Windows Client VMs | Domain-joined workstations |
| PowerShell and Command Prompt | Administration and troubleshooting |

## Network Architecture

The lab uses a private VMware Host-Only network to allow communication between the server and client virtual machines.

VMware's built-in DHCP service was disabled on VMnet10. The Windows Server DHCP service handles IP address distribution.

### Network Configuration

| Component | Configuration |
|---|---|
| Virtual Network | VMnet10 |
| Network Type | Host-Only |
| Network Address | 192.168.10.0/24 |
| Subnet Mask | 255.255.255.0 |
| Domain Name | praveen.corp |
| Domain Controller | SERVER01 |
| DNS Server | 192.168.10.10 |

### Device Configuration

| Device | Hostname | IP Address | Role |
|---|---|---|---|
| Server | SERVER01 | 192.168.10.10 | Domain Controller, DNS, DHCP |
| Client 1 | CLIENT01 | 192.168.10.100 | Domain Workstation |
| Client 2 | CLIENT02 | 192.168.10.101 | Domain Workstation |

The server uses a static IP address. Both client machines receive their IP addresses through DHCP.

## 1. Windows Server Configuration

Deployed Windows Server 2022 as the primary server for the lab.

Configured the server with the following settings:

- Hostname: SERVER01
- Static IPv4 address: 192.168.10.10
- Subnet mask: 255.255.255.0
- Primary DNS suffix: praveen.corp

Installed and configured the server roles required to provide centralized network services.

## 2. Active Directory Domain Services

Installed and configured Active Directory Domain Services.

Created the domain:

`praveen.corp`

Configured the domain structure using Organizational Units to organize departmental accounts.

### Organizational Unit Structure

```text
praveen.corp
│
└── STAFF
    ├── Finance
    ├── HR
    ├── IT
    └── Sales
```

Created departmental user accounts and security groups.

### Security Groups

- SG-IT
- SG-HR
- SG-Finance
- SG-Sales

The departmental structure provides a foundation for centralized user administration and policy management.

## 3. DNS Configuration

Configured DNS on SERVER01 to support Active Directory and internal network name resolution.

### Configuration

- Created the `praveen.corp` forward lookup zone.
- Configured host records for SERVER01, CLIENT01, and CLIENT02.
- Configured reverse lookup records.
- Verified hostname resolution.
- Tested reverse DNS resolution using `nslookup`.

### DNS Verification Commands

Forward lookup:

```cmd
nslookup praveen.corp
nslookup SERVER01.praveen.corp
```

Reverse lookup:

```cmd
nslookup 192.168.10.10
nslookup 192.168.10.100
nslookup 192.168.10.101
```

The tests successfully resolved the domain controller and both client workstations.

## 4. DHCP Configuration

Installed and configured the DHCP Server role on SERVER01.

Created an IPv4 DHCP scope to automatically assign addresses to domain clients.

### DHCP Scope Configuration

| Setting | Value |
|---|---|
| Network | 192.168.10.0/24 |
| Starting IP Address | 192.168.10.100 |
| Ending IP Address | 192.168.10.200 |
| Subnet Mask | 255.255.255.0 |
| Lease Duration | 8 days |
| DNS Server (Option 006) | 192.168.10.10 |
| DNS Domain Name (Option 015) | praveen.corp |

### DHCP Verification

Verified that both client machines successfully received DHCP leases.

| Client | Assigned IP Address |
|---|---|
| CLIENT01 | 192.168.10.100 |
| CLIENT02 | 192.168.10.101 |

Confirmed the active DHCP scope and client leases through DHCP Manager and PowerShell.

## 5. Group Policy Management

Used Group Policy Management to create and link Group Policy Objects for centralized policy administration.

### Configured Group Policy Objects

- GPO_Corp_Password
- GPO_Employee_Desktop
- GPO_IT_Restrictions

Linked the policies within the domain and relevant Organizational Units.

### Group Policy Verification

Used the following commands on domain-joined clients:

Force Group Policy update:

```cmd
gpupdate /force
```

View applied Group Policies:

```cmd
gpresult /r
```

### Verification Results

- CLIENT01 successfully applied GPO_Employee_Desktop and GPO_IT_Restrictions.
- CLIENT02 successfully applied GPO_Employee_Desktop.

Group Policy application was verified using the Resultant Set of Policy output.

## 6. Client Domain Integration

Joined two Windows client virtual machines to the `praveen.corp` domain.

### Domain-Joined Computers

- CLIENT01
- CLIENT02

Verified domain membership and confirmed that both clients could locate the domain controller.

### Verification Commands

Check the logged-in domain account:

```cmd
whoami
```

Check domain membership:

```cmd
systeminfo | findstr /B /C:"Domain"
```

Discover the domain controller:

```cmd
nltest /dsgetdc:praveen.corp
```

Verify the computer's secure channel:

```powershell
Test-ComputerSecureChannel -Verbose
```

### Results

Both client machines:

- Successfully joined the `praveen.corp` domain.
- Received DHCP addresses from SERVER01.
- Successfully discovered SERVER01 as their domain controller.
- Passed the secure channel verification test.
- Successfully authenticated using domain accounts.

## 7. Testing and Validation

Performed several tests to verify that the infrastructure and domain services were functioning correctly.

| Test | Result |
|---|---|
| VMware Host-Only network configuration | Successful |
| Windows Server static IP configuration | Successful |
| Active Directory domain deployment | Successful |
| Organizational Unit creation | Successful |
| Domain user creation | Successful |
| Security group creation | Successful |
| DNS forward lookup | Successful |
| DNS reverse lookup | Successful |
| DHCP scope configuration | Successful |
| DHCP client address assignment | Successful |
| DHCP DNS scope options | Verified |
| CLIENT01 domain joining | Successful |
| CLIENT02 domain joining | Successful |
| Domain controller discovery | Successful |
| Group Policy application | Verified |
| CLIENT01 secure channel test | Successful |
| CLIENT02 secure channel test | Successful |

## 8. Skills Demonstrated

Through this project, I developed practical experience with:

- Windows Server 2022 Administration
- Active Directory Domain Services (AD DS)
- Domain and Organizational Unit Management
- User and Security Group Administration
- DNS Configuration and Troubleshooting
- DHCP Scope Configuration and Management
- Group Policy Management
- Windows Domain Integration
- VMware Workstation Pro
- PowerShell Administration
- Windows Command-Line Tools
- Network Configuration and Troubleshooting

## Repository Structure

```text
Active-Directory-Infrastructure-Lab/
│
├── README.md
│
├── Documentation/
│   ├── Network-Configuration.md
│   ├── Active-Directory.md
│   ├── DNS-DHCP.md
│   ├── Group-Policy.md
│   └── Testing-and-Troubleshooting.md
│
├── Screenshots/
│   ├── 01-VMware-Network/
│   ├── 02-Windows-Server/
│   ├── 03-Active-Directory/
│   ├── 04-DNS-DHCP/
│   ├── 05-Group-Policy/
│   ├── 06-Client-Integration/
│   └── 07-Testing/
│
└── Network-Diagram/
```

## Project Status

Core infrastructure deployment, domain configuration, client integration, and service verification are complete.

This project provided hands-on experience building and administering a Windows Server domain environment in a virtualized network.
