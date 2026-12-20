# Hypervisor-Installation

## Objective

Set up a dedicated home server capable of running VMs.

As this was my first time even turning on this computer, I needed to verify what exactly I had available to me.

## Implementation


For this server, I chose Proxmox VE.

The reason I chose Proxmox is because it allows me to run/manage multiple OSs on a single machine with an integrated UI.

The alternative was TrueNAS, but I decided I wanted to go with the hypervisor-first platform over the storage for the sake of the VMs.

<details>
<summary>Full List Of Implementation Details</summary>

### Hardware Review

Before anything, I inspected the BIOS and prepared the computer for the new OS.

- [x] Verify hardware
- [x] Turn on virtualization support
  - [x] Intel Virtualization Technology
  Basically, Intel VTx allows multiple os's to run on your cpu while retaining control over the physical machine. this allows you to to also assign more cpu cores than you actually have.
  - [x] VT for Direct I/O
  Known as "Virtualization Technology for Directed I/O",  allows devices to be assigned direclty to vms,  like gpus or network adapters, by restricting access to memory via the IOMMU (Input-Output Memory Managment Unit)



- [x] Confirm SSD supported

  This computer actually had a weird KingFast 512 GB SSD that I've never seen before. Not that it really matters, but strange.

- [x] Verified SATA was in AHCI mode instead of RAID

  Only have one drive, AHCI was the best option.

### Preparation

To install Prox, I decided instead of flashing a USB, I would rather use my local network and grab it from there. I used my laptop (which doesn't have an Ethernet port) and iVentoy to get the ISO to the computer.

Before I could do this, there are a couple things that I needed before any installation could happen.

1. Another computer already connected to the local internet, in this case my laptop.

2. To connect my new server to the local internet.

3. iVentoy

   This is an easy way to get the ISO to the Dell. I want to explore other ways to do this and have explained more in the Alternative Deployment Methods section.

4. An ISO file of Proxmox

   After downloading iVentoy, we are going to cp this ISO into iVentoy's ISO folder.

   In this case, `C:\iVentoy\iso\`

5. Figure out the network configurations available to use.

### Execution

1. Restart the PC and absolutely obliterate your F12 key as soon as you see the Dell logo. Before you see it works too.

2. Using the One-Time Boot Menu, select "Onboard NIC". For us, it is the 3rd option.

3. If everything is ready, it will tell you the client MAC address.

   It will exit with a "No boot filename received" here, but we just need the MAC for now.

4. Configure iVentoy.

   1. Under the Configuration tab, select the IPv4 dropdown and select ProxyNet.

   2. Confirm the ISO is showing under Image Management.

      <details>
      <summary>ISO Confirmation</summary>

      ![ISO Confirmation](images/iventroy.png)

      </details>

   3. White-list MAC address (optional).

      - Navigate to Client MAC Filter.
      - Select Permit Mode.
      - Add the MAC address found earlier on the Dell.

      <details>
      <summary>Adding MAC Address</summary>

      ![Adding MAC Address](images/iventr.png)

      </details>

   4. Once these are configured, begin the iVentoy Server and restart the Onboard NIC boot on the other computer.

   5. From here, an iVentoy screen will appear. Select the boot and hit Enter.

   6. Follow through the installation prompts.

   7. At the Management Network Configuration prompt, you're going to use the information you got from the prep phase to set up your internet. I have few devices on a /24 subnet so i wasnt worried about conflict or checking dhcp but now would be a good time to do so.

   8. Now let the installation finish. When it is done, it will display a management URL consisting of the IP you chose followed by 8006.

      Example: `https://192.168.1.xxx:8006/`

   9. From here, I logged in using `root` and password.

      <details>
      <summary>Proxmox OS</summary>

      ![Final](images/done.png)

      </details>

</details>

## Alternative Deployment Methods

### Installing the OS

I wanted to learn how to use PXE. For the sake of speed, this time I just used iVentoy and uploaded the ISO that way. Later on, I will also be deploying VMs using an iPXE server from within Proxmox itself for more in-depth PXE learning.

## Problems Encountered

The only issue I had was the server failing to boot over the internet.

- Media test failure
- No boot filename received

This was an easy fix. For whatever reason, my Ethernet cable just needed to be reseated.

## Results

- Proxmox successfully installed
- Configured static IP
- Accessed web management interface from laptop
- Established foundation for future VMs

## What I Learned

- How PXE allows booting over LAN
- How to install a bare-metal hypervisor