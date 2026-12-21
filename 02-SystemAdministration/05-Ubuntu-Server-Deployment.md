# Ubuntu Server Deployment

## Objective

Get Ubuntu Server installed on my first VM and verify I can log in after removing the ISO.

I left off in [Virtual Machine Prep](../01-Infastructure/04-Virtual-Machine-Prep.md) with the Ubuntu installer running. At that point I could shut down the VM, take the ISO out and I'd still have an empty 32 GiB disk. Here's how I got from there to my first login.

## Implementation

### Preparation

In Proxmox I opened **pve0 → 100 (ubuntu-serv) → Console**. I went with English, checked the keyboard layout and selected the standard Ubuntu Server installation.

<details>
<summary>Language, keyboard and installation type</summary>

![English selected in the Ubuntu installer](images/01-installer-language.png)

![Keyboard layout and variant](images/02-keyboard-layout.png)

![Standard Ubuntu Server selected](images/03-ubuntu-server-edition.png)

</details>

### Network configuration

I had already given Proxmox a static IP. So why was Ubuntu asking me to configure the network again?

The VM has its own virtual network adapter connected to `vmbr0`. Ubuntu sees that adapter as `ens18`. Both machines are on the same LAN and each needs its own address.

| Machine | Interface | IPv4 address | Assignment |
| --- | --- | --- | --- |
| Proxmox host | `vmbr0` | `192.168.1.148/24` | Static |
| Ubuntu Server | `ens18` | `192.168.1.140/24` | DHCP |

I don't have access to the router to check the DHCP range or make a reservation, so I left Ubuntu on DHCP. The address above can change.

![VirtIO interface ens18 with a DHCP lease](images/04-dhcp-ens18.png)

I left the proxy address blank and kept the default Ubuntu archive mirror. The installer fetched package information from `us.archive.ubuntu.com` and reported that the mirror passed its tests. That gave me a way to check that Ubuntu could resolve a hostname and reach a server outside my LAN.

<details>
<summary>Proxy and archive mirror test</summary>

![Proxy address left blank](images/05-proxy-configuration.png)

![Ubuntu archive mirror passing its connection test](images/06-archive-mirror-test.png)

</details>

### Storage configuration

I selected **Use an entire disk**. Before confirming anything I checked that the installer was showing the 32 GiB QEMU disk on `scsi0`. That's the virtual disk I created for Ubuntu. The Dell's 512 GB SSD wasn't one of the choices.

I left **Set up this disk as an LVM group** checked and left LUKS encryption unchecked.

<details>
<summary>Guided storage settings</summary>

![Guided storage using the 32 GiB virtual disk and LVM](images/07-guided-lvm-storage.png)

</details>

So if I told Ubuntu to use the entire disk, why was I only getting about 15 GiB for `/`?

![Storage summary showing the root volume and 15 GiB free in ubuntu-vg](images/08-lvm-storage-summary.png)

| Where the space went | Size | What it's used for |
| --- | ---: | --- |
| BIOS boot partition | 1 MiB | Space for GRUB to boot with SeaBIOS |
| `/boot` | 2 GiB | Stores the kernel and initial RAM disk |
| `ubuntu-vg` | About 30 GiB | Storage pool managed by Logical Volume Manager (LVM) |

The part that threw me off was that last row. LVM uses the third partition as a **physical volume**, even though the disk itself is virtual. That volume supplies the space for the **volume group** called `ubuntu-vg`.

Inside that group Ubuntu created a **logical volume** called `ubuntu-lv`, formatted it as ext4 and mounted it at `/`. That took about 15 GiB. The other 15 GiB is still available in the group. I can use it to expand `/` or create another volume later.

I reviewed the layout and selected **Done → Continue** to write the changes.

<details>
<summary>Disk confirmation</summary>

![Installer asking for confirmation before writing the disk layout](images/09-confirm-disk-changes.png)

</details>

### Profile configuration

I set the hostname to `ubuntu-serv` to match the name I gave the VM in Proxmox. I also created my local Ubuntu account and password and skipped Ubuntu Pro for now.

<details>
<summary>Local account setup and Ubuntu Pro</summary>

![Ubuntu hostname and local account fields](images/10-profile-configuration.png)

![Skip for now selected for Ubuntu Pro](images/11-skip-ubuntu-pro.png)

</details>

### SSH configuration

I selected **Install OpenSSH server → Import SSH key → GitHub**, entered my GitHub username and left **Allow password authentication over SSH** unchecked.

The part I didn't understand was why Ubuntu never asked me to sign in to GitHub. Couldn't I have typed in anybody's username?

I could have. Ubuntu was looking up the public keys on that account. If I imported someone else's key, whoever held the matching private key could use it to log in to my Ubuntu account if they could reach the server.

<details>
<summary>GitHub import and authorized key</summary>

![Importing a public SSH key from GitHub](images/12-github-ssh-key-import.png)

![OpenSSH enabled with an authorized Ed25519 key and SSH passwords disabled](images/13-openssh-authorized-key.png)

</details>

The `SHA256` fingerprint is a short identifier I can use to compare keys. The line starting with `ssh-ed25519` is the public key. My private key stays on Kali.

I skipped the featured server snaps and let the installation finish.

<details>
<summary>Optional software and installation log</summary>

![Optional server snaps left unselected](images/14-featured-server-snaps.png)

![Ubuntu installation log in the Proxmox console](images/15-installation-log.png)

</details>

## Troubleshooting

### Failed unmounting cdrom.mount

When I went to reboot, I got this message.

![Ubuntu asking for removal of the installation medium](images/16-cdrom-unmount-error.png)

There isn't a physical Ubuntu disc in the Dell. The ISO was still in the VM's virtual DVD drive.

1. In Proxmox, select **100 (ubuntu-serv) → Hardware**.
2. Double-click **CD/DVD Drive (ide2)**.
3. Select **Do not use any media** and click **OK**.
4. Return to **Console** and press **Enter**.

<details>
<summary>Proxmox CD/DVD drive settings</summary>

![Editing the virtual CD/DVD drive in Proxmox](images/17-proxmox-eject-iso.png)

</details>

This disconnected the ISO from the VM. I still have it in Proxmox if I want to use it again.

## Verification

After rebooting I got the `ubuntu-serv` login prompt. I logged in with the local account I created and ran `whoami` to verify which account I was using.

<details>
<summary>Login prompt and first successful login</summary>

![Ubuntu 24.04.5 LTS login prompt on ubuntu-serv](images/18-ubuntu-login-prompt.png)

![First console login showing the Ubuntu version and whoami output](images/19-first-console-login.png)

</details>

- [x] Booted Ubuntu Server 24.04.5 LTS with the ISO disconnected.
- [x] Logged in through the Proxmox console and verified my username.
- [x] Confirmed `ens18` still had `192.168.1.140` after rebooting.
- [ ] Verify the LVM layout from inside Ubuntu.
- [ ] Test a key-based SSH login from Kali.

### Checks to run next

On Ubuntu I'll compare the space available in the root filesystem with the space still free in the volume group.

```bash
df -h /
sudo lvs
sudo vgs
```

The first command shows what I can use in `/` right now. I'll compare `LSize` in the second command with `VFree` in the third.

For SSH, I need a route from Kali to the VM. Tailscale on `pve0` lets me open the Proxmox console remotely. That alone doesn't give Kali a route to `ens18`.

Once I can reach the VM, I'll check its current IP with `ip -br addr` in the console. Then I'll run this from Kali with my Ubuntu username and the reachable VM address.

```bash
ssh -o IdentitiesOnly=yes -o PreferredAuthentications=publickey -i ~/.ssh/id_ed25519 username@vm-address
```

## What I Learned

- How the VM gets its own IP through the Proxmox bridge.
- Why using the entire disk can still leave half the space free in LVM.
- What I was authorizing when I entered my GitHub username.
- Why my password still works in the console even though I disabled password authentication over SSH.
- How to eject an ISO from a VM without deleting it from Proxmox.
