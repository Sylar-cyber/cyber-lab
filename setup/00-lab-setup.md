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
VMware: in each VM's network adapter choose **LAN Segment** and create segments named `corp`, `dmz`, `soc`, `attack`.
VirtualBox: use **Internal Network** with the same four names.
These are virtual switches with no route out except through OPNsense.

## Step 4 - Build OPNsense
1. New VM (FreeBSD 64-bit), 2 GB RAM, 2 cores, 20 GB disk, **5 network adapters**: #1 NAT, #2 `corp`, #3 `dmz`, #4 `soc`, #5 `attack`.
2. Boot the ISO, log in as `installer` / `opnsense`, install to disk, set a root password, reboot without the ISO.
3. Console option **1 (assign interfaces)**: WAN = first adapter, LAN = second, OPT1/OPT2/OPT3 = the rest.
4. Console option **2 (set IPs)**: LAN 10.10.10.1/24, OPT1 10.10.20.1/24, OPT2 10.10.50.1/24, OPT3 10.10.99.1/24. Turn on DHCP for each.
5. From a VM in `corp`, open `https://10.10.10.1` for the web interface.
6. OPNsense blocks traffic on new interfaces by default. For now add an "allow to internet" rule on each OPT interface; you'll tighten them in Phase 2 on purpose.

## Step 5 - Ubuntu and Kali
- Ubuntu Server -> adapter on `corp`. During install pick "OpenSSH server". Check it got a 10.10.10.x address: `ip a`.
- Kali -> adapter on `attack`. Check: `ip a`, then `ping 10.10.10.1` (should fail until you allow it - your first firewall lesson).

## Step 6 - Snapshots
Take a snapshot of every VM named `clean-base`. Before each lab: snapshot. After you break it: revert. Takes seconds.

## Done when
- [ ] Ubuntu can reach the internet through OPNsense (`ping 1.1.1.1`).
- [ ] You can explain why Kali can't reach Ubuntu yet, and which rule would allow it.
- [ ] Wireshark on the PC captures your own browser traffic.
- [ ] `clean-base` snapshot on every VM.

## If something breaks
Note the exact error and the step, and ask Claude in this project. Don't fix by guessing; the troubleshooting is part of the training.
