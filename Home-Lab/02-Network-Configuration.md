# Network Configuration

## Objective

Configure the home server with a static IP so I can access Proxmox from other devices on my local network.

## Network Overview

The current network config for the server
    -using ip -br addr i was able to get the following
        ![alt text](images/image.png)
        this tells us our loopback, LAN ip, and our tailscalse vpn ip.
    -to get our Default gateway, thought this is usually default to the lowest of your subnetmask, you can use ip route to your lan ip (vmbr0)



## Implementation

### Preparation

Before assigning a static IP address, I needed to determine
what network configurations were available to me.

- [ ] Identify the local subnet
- [ ] Identify the default gateway
- [ ] Identify the DNS server
- [ ] Determine the DHCP allocation range
- [ ] Identify an available static IP address

### Configuration

During the Proxmox installation, I configured the management
network interface with a static IP address.

<details>
<summary>Management Network Configuration</summary>

![Network Configuration](images/network-config.png)

</details>

### Linux Network Configuration

Proxmox stores its network configuration in:

`/etc/network/interfaces`

<details>
<summary>View Network Configuration</summary>

    auto lo
    iface lo inet loopback

    iface eno1 inet manual

    auto vmbr0
    iface vmbr0 inet static
        address 192.168.1.100/24
        gateway 192.168.1.1
        bridge-ports eno1
        bridge-stp off
        bridge-fd 0

</details>

## Verification

- [ ] Verify assigned IP address
- [ ] Verify default gateway connectivity
- [ ] Verify internet connectivity
- [ ] Verify DNS resolution
- [x] Access Proxmox management interface from laptop

## Problems Encountered

## Troubleshooting

## Results

- Successfully configured a static IP address.
- Successfully accessed the Proxmox management interface
  from another device on the local network.

## What I Learned

- Static vs dynamic IP addressing
- CIDR notation and subnet masks
- Default gateways
- DNS resolution
- Linux network bridges