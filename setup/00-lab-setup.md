# Phase 0 - Build the lab (about 6-10 hours)

## Why this design
Real companies split their network into zones so one hacked machine can't reach everything. Your lab copies that from day one,
with a firewall (OPNsense) in the middle. Every packet between zones crosses it, so you can see, log and block it - exactly what a SOC watches.

```
                 Internet
                    |
             [ PC's NAT network ]
                    |
            +---------------+
            |   OPNsense    |  firewall / router
            +---------------+
     |            |            |            |
  corp         dmz          soc        attack
10.10.10.0/24 10.10.20.0/24 10.10.50.0/24 10.10.99.0/24
 users, AD,   web servers   Wazuh SIEM    Kali
 file server  (Juice Shop)  (Phase 5)
```

The lab zones are private to the hypervisor: nothing in them can reach your home Wi-Fi devices or any work systems.

## What this PC has (checked 2026-12-14)
- 64 GB RAM, Intel i5-10400 (6 cores), 172 GB free on C:. Enough for 6+ VMs at once.
- Windows' own hypervisor is already running (WSL / memory integrity). That's fine: modern VMware and VirtualBox run on top of it, a bit slower.
- Already installed: Python 3.12, Git. Not installed: a hypervisor, Wireshark.

## Step 1 - Install the tools
| Tool | Why | Link |
|---|---|---|
| VMware Workstation Pro (free for personal use) | Runs the VMs. Works smoothly alongside Windows' hypervisor. Download needs a free Broadcom account. | https://www.vmware.com/products/desktop-hypervisor/workstation-and-fusion |
| VirtualBox (fallback if VMware gives you trouble) | Same job, fully open source | https://www.virtualbox.org/wiki/Downloads |
| Wireshark (include Npcap when asked) | See every packet | https://www.wireshark.org/download.html |
| Scapy | Build packets by hand in Python | run `pip install scapy` after Wireshark/Npcap |

## Step 2 - Download the VM images
| VM | Image | RAM / disk |
|---|---|---|
| OPNsense (firewall) | https://opnsense.org/download/ - type "dvd", architecture amd64 | 2 GB / 20 GB |
| Ubuntu Server 24.04 LTS | https://ubuntu.com/download/server | 2 GB / 25 GB |
| Kali Linux (pre-built VMware image) | https://www.kali.org/get-kali/#kali-virtual-machines | 4 GB / 80 GB |

Later phases add Windows Server 2022 (free 180-day evaluation), Windows 11 Enterprise (free 90-day evaluation) and Wazuh.

## Step 3 - Create the four lab networks
VMware: **Edit -> Virtual Network Editor -> Change Settings -> Add Network** for VMnet2, VMnet3, VMnet4, VMnet5. For each: **Host-only**, untick "Connect a host virtual adapter" (keeps your PC off the lab) and untick "Use local DHCP service" (OPNsense does DHCP). Subnets: VMnet2 `10.10.10.0` (corp), VMnet3 `10.10.20.0` (dmz), VMnet4 `10.10.50.0` (soc), VMnet5 `10.10.99.0` (attack), mask `255.255.255.0`.
VirtualBox: use **Internal Network** named `corp`, `dmz`, `soc`, `attack`.
These are virtual switches with no route out except through OPNsense.

LAN Segments (VM -> Settings -> Network Adapter -> LAN Segment) also work. We use numbered VMnets because they show up by name in the Virtual Network Editor and are easy to check.

## Step 4 - Build OPNsense
1. New VM (FreeBSD 64-bit), 2 GB RAM, 2 cores, 20 GB disk, **5 network adapters**: #1 NAT, then four on VMnet2-5.
2. Boot the ISO, log in as `installer` / `opnsense`, install to disk, set a root password, reboot without the ISO.
3. Console option **1 (assign interfaces)**: WAN = `vmx0`, LAN = `vmx1`, OPT1/OPT2/OPT3 = `vmx2`/`vmx3`/`vmx4`.
   **Gotcha:** FreeBSD numbers the cards by PCI slot, not in VMware's adapter order. Ours came out vmx1 = adapter #5. Check with `ifconfig | grep -e vmx -e ether` (console option 8) and match each MAC to the VMware adapter (VM -> Settings -> Network Adapter -> Advanced). Then put each adapter on the VMnet its OPNsense interface expects: LAN -> VMnet2, OPT1 -> VMnet3, OPT2 -> VMnet4, OPT3 -> VMnet5.
4. Console option **2 (set IPs)**: LAN 10.10.10.1/24, OPT1 10.10.20.1/24, OPT2 10.10.50.1/24, OPT3 10.10.99.1/24. Turn on DHCP for each (range .100-.200). Type the interface **number** from the list, not its name.
   **Gotcha:** OPNsense 26 hands out addresses with Dnsmasq, which at first listens on LAN only. In the web GUI open **Services -> Dnsmasq DNS & DHCP -> General -> Interfaces**, select LAN, OPT1, OPT2 and OPT3, then Save and Apply. Check from the shell: `grep -E "interface|dhcp-range" /usr/local/etc/dnsmasq.conf`.
5. From a VM in `corp`, open `https://10.10.10.1` for the web interface. Ubuntu Server has no browser, so plug Kali into VMnet2 for a moment (VM -> Settings -> Network Adapter, keep **Connected** ticked), then `sudo nmcli device connect eth0`. Put it back on VMnet5 afterwards.
6. OPNsense blocks traffic on new interfaces by default. For now add an "allow to internet" rule on each OPT interface; you'll tighten them in Phase 2 on purpose.

## Step 5 - Ubuntu and Kali
- Ubuntu Server -> adapter on VMnet2 (`corp`). During install pick "OpenSSH server". Check it got a 10.10.10.x address: `ip a`.
- Kali -> adapter on VMnet5 (`attack`). Check: `ip a`, then `ping 10.10.10.1` (should fail until you allow it - your first firewall lesson).

## Step 6 - Snapshots
Take a snapshot of every VM named `clean-base`. Before each lab: snapshot. After you break it: revert. Takes seconds.

## Done when
- [ ] Ubuntu can reach the internet through OPNsense (`ping 1.1.1.1`).
- [ ] You can explain why Kali can't reach Ubuntu yet, and which rule would allow it.
- [ ] Wireshark on the PC captures your own browser traffic.
- [ ] `clean-base` snapshot on every VM.

## If something breaks
Note the exact error and the step, and ask Claude in this project. Don't fix by guessing; the troubleshooting is part of the training.

Example from our own build: Ubuntu got no DHCP address. `tcpdump -ni vmx1 port 67 or port 68` on OPNsense showed zero packets, so the request never arrived (a wiring problem, not a DHCP setting). A static IP plus `ping 10.10.10.1` gave "Destination Host Unreachable" (no ARP reply), which confirmed it. The cause was the NIC order gotcha in Step 4. Capture first, then change things.
