# Cyber-Lab roadmap (top to bottom)

Pace: 10-15 hours a week, next to the bachelor's. Blue team first, then red, then both together.
All free: local VMs on your PC (64 GB RAM, 6 cores). Optional later: Azure free credit for Sentinel.

## The company you defend: "Mesquite Freight Co." (fictional)
You are its security team. Every phase adds a piece of the company, so by the end you run a real-looking network:
users, a domain, a file server, a web app, email, a firewall, a SIEM, and attacks happening to it.

## How every lab works (the "why first" loop)
1. **Learn why it exists** - what problem the technology solves, before any tool.
2. **See it** - an interactive visual in `visuals/`, then the same thing live in Wireshark/logs.
3. **Build it by hand** - configure it yourself; craft packets with Python when possible.
4. **Break it** - attack it, so you know how the weakness happens in the first place.
5. **Detect it** - find your own attack in the logs and the SIEM.
6. **Explain it** - write a ticket-style write-up (`writeups/TEMPLATE.md`) and a 3-sentence teach-back.

A lab is done only when you can explain it without notes. That is the gap between you and a "vibe hacker".

---

## Phase 0 - Build the lab (week 1)
- VirtualBox, isolated lab networks, an OPNsense firewall/router VM, Ubuntu and Kali VMs.
- Snapshots: how to break things and roll back in seconds.
- Guide: `setup/00-lab-setup.md`

## Phase 1 - How a computer really works (weeks 2-3)
- Bits, bytes, hex, encoding (ASCII, UTF-8, Base64) - why attackers hide things in them.
- CPU, memory, processes, threads, the stack and heap (the root of buffer overflows).
- Operating systems: kernel vs user mode, system calls, file systems, permissions.
- Linux deep dive: users/groups, permissions, processes, services, logs (`/var/log`, journald).
- Windows deep dive: processes, services, registry, NTFS permissions, Event Viewer.
- Labs: inspect a running process's memory; abuse a bad file permission; find it in the logs.

## Phase 2 - Networking from the wire up (weeks 4-8)
- OSI vs TCP/IP model, encapsulation (visual: `visuals/packet-journey.html`).
- Ethernet, MAC, switches, ARP -> lab: ARP spoofing, then detect it.
- IP, subnetting, routing, NAT -> lab: build the company's subnets on OPNsense.
- TCP and UDP: handshake, sequence numbers, flags, teardown -> lab: craft a handshake by hand with Scapy, run a port scan and read it in Wireshark.
- DNS, DHCP, HTTP, TLS -> labs: run your own DNS server, DNS tunneling, decrypt your own TLS in Wireshark.
- Firewalls, VPNs, proxies -> lab: write firewall rules, then bypass a weak one.

## Phase 3 - Windows enterprise and Active Directory (weeks 9-11)
- Build the company domain: Windows Server (free 180-day eval) + Windows 11 client (free 90-day eval).
- Users, groups, OUs, Group Policy, DNS in AD.
- How authentication really works: NTLM, Kerberos tickets, password hashes.
- Labs: Kerberoasting and pass-the-hash explained from the protocol up, then the Windows event IDs they leave.

## Phase 4 - Crypto, identity and web basics (week 12)
- Hashing vs encryption vs encoding, symmetric/asymmetric, PKI, certificates, TLS handshake.
- Passwords: salting, cracking with Hashcat on your own hashes.
- Web: HTTP requests, cookies, sessions, same-origin, how a login works.

## Scripting thread (runs through every phase)
- Bash and PowerShell for daily admin and investigation.
- Python for security: parse logs, call APIs, craft packets, automate triage.

## Phase 5 - Blue team / SOC analyst (weeks 13-22) <- matches the Tier 1 jobs
- Logging: Sysmon, Windows Security events, Linux auditd, firewall logs.
- SIEM: Wazuh (free SIEM/XDR) collecting from every company machine; write your own detection rules.
- MITRE ATT&CK: map every attack you run to a technique.
- **SOC simulator:** a script fires real attack techniques (Atomic Red Team) at random times; you work the alert queue like a shift: triage, artifact analysis (IPs, domains, hashes, email headers), contain (isolate host, block IP), ticket, escalate, shift handover.
- Phishing and email analysis, basic malware triage (static + sandbox), threat intel lookups.
- Incident response: a full mock incident from first alert to report.
- Optional: Security Onion (network monitoring) once the basics are solid.

## Phase 6 - Cloud security (weeks 23-26)
- Azure free account: Microsoft Sentinel and Defender, KQL queries, a honeypot VM catching real internet attacks.
- AWS free tier: IAM, logging (CloudTrail), common misconfigurations.

## Phase 7 - Red team (weeks 27-38)
- Recon and scanning (you'll already know why scans look the way they do).
- Web app attacks on your own targets (OWASP Juice Shop, DVWA): SQL injection, XSS, broken auth - each explained from how the code fails.
- Exploitation and privilege escalation on Linux and Windows.
- Active Directory attack paths (BloodHound) against your own domain.
- Every attack ends with: which log caught it, and the detection rule you wrote.

## Phase 8 - Purple team capstone (weeks 39-42)
- Full engagement on Mesquite Freight: attack it end to end, then investigate it as the SOC.
- Portfolio: GitHub repo of write-ups, detection rules and diagrams.

## Certificates along the way
- After Phase 4: ISC2 CC (often free) or CompTIA Security+.
- After Phase 6: Microsoft SC-200 (Sentinel/Defender - the stack in most SOC jobs).
- After Phase 7: CySA+ (blue) or PNPT/OSCP (red), depending on where you're heading.

## Free practice platforms (extras, not required)
TryHackMe free rooms, LetsDefend free SOC alerts, CyberDefenders, Blue Team Labs Online, Splunk Boss of the SOC datasets.
