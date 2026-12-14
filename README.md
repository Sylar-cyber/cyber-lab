# Cyber-Lab

A home cybersecurity lab built to give real hands-on experience: blue team first, then red team, with deep fundamentals underneath both.
Everything runs free on this PC. You play the security team of a fictional company, **Mesquite Freight Co.**

## Start here
1. Read `ROADMAP.md` (the whole path, top to bottom).
2. Build the lab: `setup/00-lab-setup.md`.
3. Open `visuals/packet-journey.html` in a browser for the first visual.
4. Track progress in `PROGRESS.md`.

## Folders
| Folder | What's in it |
|---|---|
| `setup/` | How to build and reset the lab (VMs, networks, snapshots) |
| `phase-1-computers/` ... | Lab guides, one folder per phase |
| `visuals/` | Interactive pages that show what is happening (packets, handshakes, attacks) |
| `writeups/` | Your ticket-style write-ups; `TEMPLATE.md` to copy |
| `tools/` | Scripts we build (packet crafting, SOC simulator, log parsers) |

## Lab rules
- Lab networks stay isolated from your home network and from any work or business systems. Attacks only ever target lab machines you own.
- Snapshot before every lab. Broken is fine; that's the point.
- Every lab ends with a write-up and a teach-back: if you can't explain why it works, it isn't done.
