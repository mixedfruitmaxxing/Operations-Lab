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

- [x] Hypervisor installation
- [x] Network configuration
- [x] Remote access
- [ ] Virtual machine provisioning


### Phase 2 - Network Deployment Infrastructure

- [ ] Provision Ubuntu Server VM
- [ ] Create isolated virtual network
- [ ] Configure DHCP server
- [ ] Configure TFTP server
- [ ] Deploy iPXE bootloader
- [ ] Configure HTTP server
- [ ] Network boot an empty virtual machine
- [ ] Install an operating system over the network
- [ ] Document and troubleshoot failures
- [ ] Automate operating system installation

### Phase 3 - Systems Administration

- [ ] Windows Server deployment
- [ ] Active Directory
- [ ] Linux server administration
- [ ] User and permission management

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
