# Cyber-Lab: context for Claude

Owner is studying for a bachelor's in cybersecurity (has an associate's) and wants real, job-ready hands-on experience, aiming first at remote SOC Tier 1 jobs (example target: Nightwing Cyber Defense Analyst Tier 1, which asks for SIEM/EDR, Sentinel, Security+/ISC2 CC).

Choices made (2026-12-14):
- 10-15 hours a week.
- Level: knows some networking/OS, with gaps; wants a full refresh and deep "why it works" fundamentals, not just tool steps.
- Blue team first, then red, then purple capstone.
- Free only: build everything ourselves on this PC (64 GB RAM, i5-10400, Windows 11 Home with Windows' hypervisor running). Cert exams later.
- Wants interactive visuals for concepts (like `visuals/packet-journey.html`), then the same thing seen live in Wireshark/logs.

How to work here:
- Follow `ROADMAP.md`; every lab uses the loop Learn why -> See -> Build -> Break -> Detect -> Explain, and ends with a write-up from `writeups/TEMPLATE.md`.
- Teach, don't just do: explain the reason behind each step; quiz the owner before marking a lab done in `PROGRESS.md`.
- Attacks only against lab VMs on the isolated lab networks. Never against the owner's business systems, the home network or anything not owned.
- Never commit secrets, passwords, real public IPs of owner systems, VM images/ISOs or live malware samples.
- Status: Phase 0 guide and packet-journey visual written; owner is starting Phase 0. Next to write: Phase 1 lab guides.
