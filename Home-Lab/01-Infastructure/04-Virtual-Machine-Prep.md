
# Virtual Machine Prep

## Objective

Get my first VM to boot into the Ubuntu Server installer and be able to see it from my laptop while I'm away from the Dell.

When I [installed Proxmox](01-infrastructure.md) I had to get the ISO from my laptop to the Dell using iVentoy. This time the computer I'm trying to boot doesn't even exist yet. So where do I put the ISO?

## Implementation

### Preparation

For my first VM I'm going with Ubuntu Server. I want to get familiar with administering a Linux server before I start putting services like DNS on it.

The Dell has an i5-6500, 16 GB of RAM and one 512 GB SSD. I already know what's in the computer. What I need to figure out now is how much of it I can actually use.

From the Proxmox web interface, select `pve0` and open Shell.

- [x] Check how much memory is available.
        ![alt text](images/image-4.png)
- [x] Find out where I can upload an ISO.
- [x] Find out where I can create a virtual disk and how much space is available there.

![alt text](images/image-7.png)

```bash
pvesm status
cat /etc/pve/storage.cfg
```

<details>
<summary>What I'm looking for in the output</summary>

#### `memory`

I'm looking at how much RAM is available here, this is a new computer so we have about 12 Gi free.

Linux uses some of the RAM for cache and can give some of it back when it's needed. Just looking at `free` would leave that out. So we can run `free -h` to see how much is being shared. As you can see in the screenshot below we have about 50 Mi shared.

![alt text](images/image-6.png)

| Column | Description |
|---|---|
| total | Total usable physical RAM |
| used | Memory currently in use, calculated as total minus available |
| free | Memory that is completely unused |
| shared | Memory primarily used by tmpfs and shared memory |
| buff/cache | Memory used for buffers, filesystem cache and reclaimable kernel data |
| available | Estimated memory available for new applications without swapping |

The main thing I'm looking at here is available memory.
Linux uses unused RAM to cache data for faster access and can reclaim some of that memory when needed. This is why I'm looking at available instead of just free.

#### `pvesm status`

`pvesm` is the Proxmox storage manager. I can use the storage name to match the available space here to the configuration below.

#### `cat /etc/pve/storage.cfg`

An ISO is an image, so why wouldn't I put it under `images`?

- `iso` is for the installation media.
- `images` is for the VM disks.

</details>

| What I need | Storage name on pve0 | Available space |
|---|---|---|
| Ubuntu Server ISO | local | ~95% |
| VM disk | local-lvm | 100% |

### VM Configuration

#### CPU and RAM

I'm starting with 2 vCPUs and 4 GiB of RAM. Giving Ubuntu 2 vCPUs doesn't mean 2 of the Dell's cores are now dedicated to Ubuntu. Proxmox can schedule other work on those cores as well.

I still want to run Windows Server on this same computer later on, so I'm going to see how much Ubuntu actually uses before giving it more.

#### Storage

The easiest way for me to picture this is the DVD drive that's already in the Dell. I can take a disc out of that drive without taking the SSD out of the computer.

Same thing here. The Ubuntu ISO goes in the VM's virtual DVD drive. Ubuntu will install onto the 32 GiB virtual disk. Once the install is done I can eject the ISO and boot off the disk.

#### Network

This is where the bridge from [Network Configuration](02-Network-Configuration.md#persistent-network-configuration) comes in.

The Dell only has one Ethernet cable plugged into it. I'm going to connect the VM's virtual network adapter to `vmbr0`, which already has `nic0` connected to it.

I still don't know the DHCP range on this network. Instead of picking an IP right next to the Dell's and hoping nobody's using it, I'm going to let the DHCP server assign one to Ubuntu.

### Execution

#### 1 - Download the [Ubuntu Server 24.04 LTS amd64 ISO](https://releases.ubuntu.com/24.04/).

1. Go to **PVE**
2. Select **local (pve0)**
3. Select **ISO Images**
4. Click **Download from URL**
5. Paste the URL to download

   **Optional** - Proxmox allows you to verify the integrity of the files via the **Advanced** checkbox. From here you can get the hashes from Ubuntu and cross-check them to make sure you have the correct file.

   Ubuntu provides them from the following link:

   <https://releases.ubuntu.com/24.04/SHA256SUMS>

   ![alt text](images/image-9.png)

6. Click **Query URL**

    <https://releases.ubuntu.com/24.04/ubuntu-24.04.5-live-server-amd64.iso'>

   ![alt text](images/image-10.png)

Downloaded and checksum verified and our ISO was downloaded to `/var/lib/vz/template/iso/`.

![alt text](images/image-11.png)

#### Create the VM

##### 1 - Click the **Create VM** button in the top right corner

##### 2 - Apply the configuration settings as follows:

###### General

![alt text](images/image-12.png)

| Setting | Configuration | Comments |
|---|---|---|
| Node | pve0 | Name of this computer |
| VM ID | Next available | With none created, we start at 100 |
| Name | ubuntu-serv | Name of VM |

###### OS

![alt text](images/image-13.png)

| Setting | Configuration | Comments |
|---|---|---|
| Use CD/DVD disc image | Enabled | Mounts ISO as virtual DVD |
| Storage | Local | Location of install media |
| OS | Ubuntu Server 24.04 LTS (amd64) | |
| Guest OS | Linux | Configures Linux VM defaults |
| Version | 7.x - 2.6 Kernel | Compatibility profile for Linux |

The other options for the OS panel were:

- **Use Physical CD/DVD Drive**
  - Use an actual DVD in the optical drive
- **Do not use any media**
  - Useful for network booting through PXE like we did for Proxmox, or attaching an existing virtual disk

###### System

![alt text](images/image-8.png)

| Setting | Configuration | Comments |
|---|---|---|
| Graphics card | Default | Virtual graphics adapter |
| Machine | Default (i440fx) | Virtual motherboard |
| SCSI controller | VirtIO SCSI single | Allows VMs to have their own virtualization-aware VirtIO drivers to communicate efficiently with the hypervisor |
| QEMU Agent | Disabled | Allows Proxmox to communicate with operating system. We will install this later. |
| BIOS | Default (SeaBIOS) | Legacy BIOS, modern is UEFI |
| Add TPM | Disabled | Trusted Platform Module, hardware-backed security, we don't need this for now |

###### Disks

![alt text](images/image-14.png)

| Setting | Configuration | Comments |
|---|---|---|
| Bus/Device | SCSI 0 | Determines how vDisk connects to vMotherboard. Other options include IDE, SATA, and VirtIO Block. 0 indicates the first disk. |
| SCSI Controller | VirtIO SCSI single | Allows each virtual disk to have its own controller and optional I/O thread |
| Storage | local-lvm | Where the vDisk is stored |
| Disk Size | 32 GiB | Storage capacity available to VM |
| Format | Raw | vDisk format without additional image metadata |
| Cache | Default (No cache) | Bypasses the host's cache. Ubuntu can still perform its own. |
| Discard | Enabled | Allows the VM to tell host of unused space |
| I/O Thread | Enabled | Allows disk operations to be handled by a separate thread instead of competing with other processes in your main event loop. Increases efficiency but not necessarily speed. |
| SSD Emulation | Enabled | Tells the operating system that the vDisk is non-rotational storage, aka it's not an actual disk that spins |
| Read-only | Disabled | Allows data to be written |
| Backup | Enabled | Includes vDisk in VM backups |
| Skip Replication | Disabled | When enabled, this excludes disk from replication |
| Async I/O | Default (io_uring) | Allows multiple I/O requests |

###### CPU

![alt text](images/image-15.png)

| Setting | Configuration | Description |
|---|---|---|
| Sockets | 1 | Number of vProcessor sockets, a CPU fills a socket |
| Cores | 2 | Number of cores per vSocket, a CPU can have multiple threads depending on the processor |
| Type | host | Exposes supported CPU features to the VM. Because I only have one node at the moment, we will select host. When more nodes are added, we will choose a CPU type. This can help with things like live migration between nodes. |
| Total Cores | 2 | Sockets multiplied by cores per socket |
| vCPUs | 2 | Sockets × Cores = Max vCPU |
| CPU Limit | Unlimited | No additional restriction on CPU time |
| CPU Units | 100 | Relative CPU scheduling weight during contention, defaults to 100 |
| CPU Affinity | All Cores | Allows host to schedule work across all available cores |
| NUMA | Disabled | Non-Uniform Memory Access, this is for large enterprise servers where some memory is physically closer. Unnecessary for our current hardware/workload. |
| Extra CPU Flags | Default | Individual processor features remain at their defaults |

###### Memory

![alt text](images/image-16.png)

| Setting | Configuration | Description |
|---|---|---|
| Memory | 4096 MiB | Max RAM allocated to the VM |
| Minimum Memory | 2048 MiB | Min RAM during auto-ballooning |
| Shares | Default (1000) | Relative priority when distributing memory between VMs |
| Ballooning Device | Enabled | Allows Proxmox to reclaim and return memory if other devices need to borrow memory from this VM |
| Allow KSM | Enabled | Kernel Samepage Merging allows identical memory pages to be merged to reduce RAM usage, works across VMs. |

###### Network

![alt text](images/image-17.png)

| Setting | Configuration | Description |
|---|---|---|
| No network device | Unchecked | Allows VM to have vNetwork adapter |
| Bridge | vmbr0 | Connects VM to existing vSwitch |
| VLAN Tag | No VLAN | Lets traffic pass without adding a VLAN tag. In the future, we could add tags to different network segmentations, ex. management, employee workstations, servers, etc. |
| Firewall | Enabled | Allows Proxmox firewall rules to apply to this interface |
| Model | VirtIO (paravirtualized) | vNetwork adapter designed to communicate efficiently with the hypervisor |
| MAC Address | Auto | Auto-generates a MAC address for the vAdapter |
| Disconnect | Disabled | Simulates unplugging an Ethernet cable when enabled |
| Rate Limit | Unlimited | Limits network bandwidth in MB/s |
| MTU | Same as bridge | Maximum Transmission Unit from the bridge, largest IP packet that can be transferred without fragmenting into smaller packets. |
| Multiqueue | Default | Allows network traffic processing across multiple vCPUs when configured. This is much like I/O threads. |

###### Confirm

![alt text](images/image-18.png)

<details>
<summary><strong>Booting</strong></summary>

I've included the screenshots here for the sake of following along, for a more in-depth description there will be a section where I explain all the different processes and explanations.

![alt text](images/image-23.png)

![alt text](images/image-24.png)

![alt text](images/image-25.png)

![alt text](images/image-26.png)

![alt text](images/image-27.png)

![alt text](images/image-28.png)

![alt text](images/image-29.png)

![alt text](images/image-30.png)

![alt text](images/image-31.png)

![alt text](images/image-32.png)

![alt text](images/image-33.png)

![alt text](images/image-34.png)

![alt text](images/image-35.png)

![alt text](images/image-36.png)

![alt text](images/image-37.png)

![alt text](images/image-40.png)

![alt text](images/image-41.png)

We are now logged in

</details>

## Troubleshooting

<details>
<summary>What I'd check if the VM doesn't boot</summary>

- If I can't find the ISO in the wizard, check which storage I uploaded it to and whether the upload finished.
- If I get a "No bootable device" message, check the VM's CD/DVD drive under **Hardware** and the boot order under **Options**.
- If I see the Ubuntu installer but it doesn't get an IP, the ISO already did its job. Check that the virtual network adapter is connected to vmbr0 and that the installer is set to use DHCP.

</details>

![alt text](images/image-38.png)

After finishing the boot installation menu I came across the screenshot above.

Ubuntu is trying to unmount the installation ISO before rebooting.

It's essentially telling me to remove the installation DVD, since this is a VM and not a physical machine we do that through Proxmox.

1. In Proxmox select the VM, `100 (ubuntu-serv)`
2. Click **Hardware**
3. Double-click **CD/DVD Drive (ide2)**
4. Select **Do not use any media**
5. Click **OK**

![alt text](images/image-39.png)

Now we return to the console and press **Enter** and we can begin the login phase.

![alt text](images/image-40.png)

## Verification

### Virtual Machine Creation

On `pve0` hosts run

```bash
qm list
```

![alt text](images/image-19.png)

- [x] Confirm VM ID and name — `100 ubuntu-serv`
- [x] Confirm allocated memory — `4096`
- [x] Confirm boot disk size — `32 GB`

### Hardware Configuration

```bash
qm config 100
```

This reads the VM's config at `/etc/pve/qemu-server/100.conf`

![alt text](images/image-20.png)

- [x] Confirm CPU configuration
    - 1 socket
    - 2 cores
    - CPU type: host
    - NUMA disabled
- [x] Confirm memory configuration
    - 4096 MiB maximum memory
    - 2048 MiB minimum memory
    - Memory ballooning enabled
- [x] Confirm virtual disk configuration
    - Storage: local-lvm
    - Disk: vm-100-disk-0
    - Disk size: 32 GiB
    - Bus/Device: SCSI 0
    - SCSI controller: VirtIO SCSI single
    - Discard enabled
    - I/O thread enabled
    - SSD emulation enabled
- [x] Confirm network bridge assignment
    - Network adapter: VirtIO
    - Bridge: vmbr0
    - Firewall enabled on interface


### Storage Allocation

```bash
pvesm list local-lvm --vmid 100
```

`pvesm` is Proxmox VE Storage Manager

![alt text](images/image-21.png)

- [x] Confirm virtual disk exists on local-lvm — `VMID 100`

### Boot Verification

```bash
qm status 100
```

![alt text](images/image-22.png)

- [x] Confirm VM is running
- [x] Confirm Ubuntu installation media boots successfully — good

## What I Learned

This was a large section and required me to research and learn a lot of concepts and ideas. Some of those ideas were:

- SCSI Controllers
- Kernel Samepage Merging
- NUMA
- Why we aren't running VMs inside Ubuntu Server.
- Why a virtual disk benefits from its own I/O thread.
- What non-rotational storage means.
- Why virtual sockets exist.
- How CPU type affects live migration.
- Why CPU units use 100 instead of 1.
- How vCPUs differ from physical cores.
- How ballooning and KSM optimize limited physical memory.
