# Network Configuration

## Objective

Configure the home server with a static IP so I can access Proxmox from other devices on my local network.

## Network Overview

Current network configuration for the server.

| Parameter | Configuration |
|-----------|---------------|
| Network | 192.168.1.0/24 |
| Server IP | 192.168.1.148 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.1.1 |
| DNS Server | 192.168.1.1 |
| Network Bridge | vmbr0 |
| Management Port | 8006 |

The goal here is to get onto Proxmox from any other capable device on LAN.

## Implementation

### Preparation

Before assigning a static IP address, I needed to determine what network configurations were available to me.

> Note: The static IP was already set during Proxmox installation. This is verification the configuration afterward.

### Local Subnet

- [x] Identify local subnet

I was able to get the assigned IP addresses and network interfaces using the following

```bash
ip -br addr
```

<details>
<summary>Network Interface Output</summary>

![Network Interfaces](images/image.png)

</details>

This tells us our loopback address, LAN IP, Tailscale VPN IP and the subnet lengths of each.

The most important of which our /24 network.

### Default Gateway

- [x] Identify default gateway

the default gateway is usuallt assigned to the first usable address of a subnet by default but can be changed later on

You can verify the gateway using:

```bash
ip route
```

<details>
<summary>Routing Table</summary>

![Routing Table](images/image-1.png)

</details>

As you can see, the default gateway is 192.168.1.1.

### DNS Server

- [x] Identify DNS server

To find DNS servers configured on your device, look to your DNS resolver configuration file and look for lines beginning with `nameserver`.

```bash
cat /etc/resolv.conf
```

<details>
<summary>DNS Configuration</summary>

![DNS Configuration](images/image-2.png)

</details>

### DHCP Configuration

- [ ] Determine DHCP allocation range
- [ ] Identify DHCP reservations

Currently unknown, Temporary limited access to router information.

### Persistent Network Configuration

- [x] Identify persistent network configuration

Proxmox stores its network interface configuration in the following file.

```bash
cat /etc/network/interfaces
```

#### `auto lo`

automatically brings up the lo interface during boot

#### `iface lo inet loopback`

- **interface (iface)**
  - keyword that brings definition.
- **lo**
  - the virtual interface name, how the host talks to itself, always 127.0.0.1 but can be anything within 127.0.0.0/8
- **inet**
  - use IPv4 ip address, if want ipv6 use inet6
- **loopback**
  - the "method", or how the interface is brought up. other methods are:
    - `Static` - (manual ip)
    - `dhcp` - (get an ip from a server)
    - `auto + dhcp` - (bring up at boot automatically)
    - `manual` - (iface config will not be assigned automatically)

this format is the format that is used throughout this page.

---

#### `iface nic0 inet manual`

- the interface 'nic0' is an ipv4 address that is only brought up on request
- in this case nic0 is my physical ethernet adapter

#### `auto vmbr0`

automatically bring up vmbr0 at boot

in this case vmbr0 is our virtual switch and we are setting it up below

#### `iface vmbr0 inet static`

the interface vmbr0 uses a ipv4 address under the following static settings

- **`address 192.168.1.148`**
  - (ipv4 address)

- **`gateway 192.168.1.1`**
  - (default route)

- **`bridge-ports nic0`**
  - (connect nic0 to the bridge, like connecting an ethernet to the switch)

- **`bridge-stp off`**
  - disables Spanning Tree Protocol
    - stp stops layer2 broadcast storms, like feedback from two microphones making each other louder, by blocking redundant forwarding paths
    - in this case, we dont have any redundant paths that would cause feedback so we can keep this off

- **`bridge-fd 0`**
  - forward delay, the time between listening/learning before forwarding

---

![alt text](images/image-3.png)

This configuration determines how network interfaces and bridges are connected and setup and will play a key role in future vms.

## Results

- Successfully accessed Proxmox from another device on the local network.

## What I Learned

- Static vs. dynamic IP addressing
- Subnet masks and CIDR notation
- Default gateways
- DNS resolution
- Linux network bridges
- Persistent network configuration



