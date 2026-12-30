# Active Directory Infrastructure Lab

This project documents an Active Directory lab environment built in VMware
Workstation Pro. The lab demonstrates core Windows Server infrastructure
services and domain administration tasks in an isolated environment.

## Lab Overview

The environment includes:

- Active Directory Domain Services (AD DS)
- DNS
- DHCP
- Group Policy Objects (GPO)
- Department-based user accounts
- Security groups
- Windows client computers joined to the domain

## Goals

- Build a Windows domain environment from scratch
- Centralize authentication and authorization
- Organize users and resources by department
- Configure and manage domain network services
- Apply policies consistently across domain computers
- Practice common Active Directory troubleshooting tasks

## Environment

The lab is intended to run in VMware Workstation Pro.

The virtual machines should include:

- A Windows Server domain controller
- One or more Windows client machines
- A private virtual network for the lab

## Core Configuration

### 1. Domain Controller

- Install Windows Server
- Configure a static IP address
- Promote the server to a domain controller
- Install Active Directory Domain Services

### 2. DNS

- Install and configure DNS
- Verify that AD-integrated DNS zones are created
- Test name resolution from domain computers

### 3. DHCP

- Install and configure the DHCP server role
- Create an IPv4 scope for the lab network
- Configure the domain controller or router address as the DNS server
- Authorize DHCP in Active Directory

### 4. Active Directory Structure

- Create organizational units for departments
- Create user accounts and place them in the appropriate organizational units
- Create security groups and assign users based on their roles
- Add domain computers to the appropriate organizational units

### 5. Group Policy

- Create and link GPOs at the domain or organizational unit level
- Configure user and computer settings for the lab
- Use `gpupdate /force` and `gpresult` to validate policy application

### 6. Domain Clients

- Configure client network settings
- Join Windows clients to the domain
- Sign in with a domain account
- Verify DNS, DHCP, authentication, and policy behavior

## Recommended Validation

Run the following checks after configuration:

- Verify domain and DNS health
- Confirm that DHCP leases are issued
- Join a client computer to the domain
- Confirm domain account login on a client
- Verify group membership
- Verify that linked GPOs apply to the correct users and computers

Useful PowerShell commands include:

```powershell
Get-ADDomain
Get-ADUser -Filter *
Get-ADGroup -Filter *
Get-DnsServerZone
Get-DhcpServerv4Scope
Get-GPO -All
```

Useful client commands include:

```powershell
ipconfig /all
Get-ADComputer $env:COMPUTERNAME
gpupdate /force
gpresult /r
```

## Security Considerations

This lab is designed for learning and testing. Keep it isolated from production
systems and use lab-only credentials and configurations. Do not expose the lab
domain controller or virtual network to untrusted networks.

## Author

Praveen Arul
