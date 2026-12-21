
# Home Lab

## Project Overview

I am building a miniature enterprise environment where I can learn and demonstrate how to troubleshoot, secure, and administer IT infrastructure.

My approach is to build this environment in phases. During those phases, I will break things, troubleshoot problems, and document what I'm doing, why I'm doing it, and what I've learned.

## Objectives

- Develop system administration skills.
- Understand networking and virtualization.
- Recreate and troubleshoot real-world IT issues.
- Learn how to secure and maintain infrastructure.
- Automate repetitive tasks.
- Deploy useful applications.

## Hardware

Currently, I'm running a two-computer setup. The server is a used Dell OptiPlex that I picked up for around $60.

| Component | Specs |
|---|---|
| CPU | Intel Core i5-6500 |
| RAM | 16 GB DDR4 |
| Storage | 512 GB SATA SSD |
| Manufacturer | Dell |

## Current Environment

- Dell OptiPlex Server
  - Proxmox VE
  - Tailscale
  - Static IP configuration
- Laptop
  - Windows 11
  - Kali Linux live bootable USB drive
  - Tailscale

## My Roadmap

### Phase 1 - Infrastructure

- [x] Hypervisor Installation
    - Hardware inspection and virtualization support
    - BIOS configuration
    - PXE booting with iVentoy
    - Proxmox VE installation

- [x] Network Configuration
    - Static IP addressing and subnetting
    - Default gateway and DNS configuration
    - Linux network bridges
    - Persistent network configuration

- [x] Remote Access
    - Tailscale VPN deployment
    - Remote management
    - Hostname resolution
    - Remote connectivity verification

- [x] Virtual Machine Provisioning
    - ISO management and checksum verification
    - Virtual hardware configuration
    - CPU and memory allocation
    - Virtual storage and networking
    - Resource management and verification

### Phase 2 - Systems Administration

- [ ] Ubuntu Server Deployment
    - Linux installation and configuration
    - Disk partitioning and LVM
    - SSH and public key authentication
    - Post-installation verification

- [ ] Linux Server Administration
    - Package management and system updates
    - Service and process management
    - System logging and diagnostics
    - Resource monitoring
    - Scheduled tasks and cron jobs

- [ ] Linux User and Permission Management
    - User and group administration
    - File ownership and permissions
    - Sudo privileges
    - Access Control Lists (ACLs)

- [ ] Storage Administration
    - Physical and logical volumes
    - Filesystem management
    - Disk mounting and persistent mounts
    - Storage expansion and troubleshooting

- [ ] Internal DNS Server
    - DNS server deployment
    - Forward and reverse lookup zones
    - DNS record management
    - Name resolution and troubleshooting

- [ ] Reverse Proxy Configuration
    - Nginx deployment
    - Virtual hosts
    - Internal service routing
    - HTTP request handling

- [ ] Internal HTTPS Certificates
    - Public Key Infrastructure (PKI)
    - Internal Certificate Authority (CA)
    - Certificate issuance and distribution
    - TLS configuration and verification

- [ ] Windows Server Deployment
    - Windows Server installation
    - Server roles and features
    - Network configuration
    - Remote administration

- [ ] Active Directory Deployment
    - Active Directory Domain Services (AD DS)
    - Domain controller configuration
    - Organizational Units (OUs)
    - Domain integration and authentication

- [ ] Active Directory User and Permission Management
    - User account provisioning
    - Security groups
    - NTFS and shared folder permissions
    - Role-based access control (RBAC)
    - Account lifecycle management

- [ ] Group Policy Management
    - Group Policy Objects (GPOs)
    - Password and account lockout policies
    - Endpoint configuration
    - Policy inheritance and troubleshooting

- [ ] PowerShell Administration
    - PowerShell fundamentals
    - Active Directory automation
    - Bulk user provisioning
    - System administration scripts
    - Automated reporting

### Phase 3 - Network Deployment

- [ ] Isolated virtual network
- [ ] DHCP server configuration
- [ ] TFTP server configuration
- [ ] Manual PXE server
- [ ] iPXE and HTTP boot
- [ ] Automated OS deployment

### Phase 4 - Technical Demonstrations

- [ ] Account access troubleshooting
- [ ] Endpoint diagnostics
- [ ] Network troubleshooting
- [ ] Application support

### Phase 5 - Security and Automation

- [ ] System hardening
- [ ] Centralized logging and monitoring
- [ ] PowerShell automation
- [ ] Backup and recovery
