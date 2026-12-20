# Remote Access

## Objective

Access Proxmox from my laptop without having to be on the same LAN as the Dell.

The server isn't located at my house after getting everything installed and logging into proxmox, I still needed to be able to get back into it regardless of where i am.

The solution to this, a vpn.

## Implementation

the vpn i decided to go with is Tailscale.

Tailscale is a mesh vpn built around WireGaurd. unlike most vpns this isnt built for anonimity but is built around creating a private tunnel where devices can interact.

This shared internet tunnel is called a 'tailnet'

for future vms i am going to setup my own wiregaurd confguration instead of using tailscale.


### Execution

The goals here are pretty sraightforward and simple

- [x] Access Proxmox from my laptop on the LAN
- [x] Install Tailscale on the Proxmox host server
- [x] Connect my laptop and the Dell to the same tailnet

1. From the Proxmox web interface, select `pve0` and open the shell.

2. install tailscale
    curl -fsSL https://tailscale.com/install.sh | sh


3. Once [Tailscale is installed](https://tailscale.com/docs/install/linux), bring it up on the server.

   ```bash
   tailscale up
   ```

   The first time you do this it gives you a link, just sign in on the other device, in this case my laptop and log in to connect the Dell to my tailnet.

3. Connect the laptop to the same tailnet.

   Opening the link on my laptop took care of the Dell. I still needed Tailscale running on the laptop itself. luckily i already use tailscale so that wasnt an issue here.

4. Get the Tailscale IP of the Dell.

   ```bash
   ip -br addr
   ```

   If you look back at the [network configuration](02-Network-Configuration.md#local-subnet), this is the same command I used to find my LAN IP. This time I'm looking at the line i blocked off.

   | Interface on pve0 | IPv4 address | When I use it |
   |---|---|---|
   | vmbr0 | 192.168.1.148 | On the same LAN as the Dell |
   | tailscale0 | 100.x.x.x | Connected through Tailscale |

   <details>
   <summary>Getting just the Tailscale IPv4 address</summary>

   ```bash
   tailscale ip -4
   ```

   Run this on the Dell. If I run it on my laptop I'm going to get the laptop's IP.

   </details>

5. From the laptop, i open my browser and go to that url `https://100.x.x.x:8006` using the Dell's actual Tailscale IP.

   Same server, same Proxmox login, same port. All I changed in the URL was the IP.

## Problems Encountered

I wanted to be able to type something that wasnt the ip everytime while i was on my laptop, i chose `proxxymoxxy` instead of remembering both IPs, so I put both of them under the same name in `/etc/hosts` on my laptop.

My next question was how do I get it to go to port 8006 by default?

## Troubleshooting

Basically I was trying to get the hosts file to do two different things.

- `proxxymoxxy` is the name I chose gave the server ip on my laptop.
- `/etc/hosts` is where I told the laptop what IPs go with that name.
- `:8006` tells the browser what port to connect to.

Putting both IPs under the same name doesn't tell my laptop which one I want to use when I'm away. For now the easiest way to make sure I'm going through Tailscale is to use the Dell's Tailscale IP directly and include the port.

<details>
<summary>What I'd check if I couldn't get back into Proxmox</summary>

From the laptop with Tailscale running, replacing 100.x.x.x with the Dell's Tailscale IP:

```bash
tailscale status
tailscale ping 100.x.x.x
```

1. Does the Dell show up and is it online?
2. Can I reach the Dell through Tailscale?
3. Can I get to the Proxmox login page on port 8006?

</details>

## Results

- [x] Accessed the Proxmox web interface from outside the server's LAN using Tailscale.
- [ ] Check which devices on my tailnet are allowed to reach the management port.

## What I Learned

- Why the Dell has two different IPv4 addresses I can use to get to the same page.
- Why opening the sign-in link on my laptop didn't connect both devices.
- Why I still have to add `:8006` even after editing `/etc/hosts`.
