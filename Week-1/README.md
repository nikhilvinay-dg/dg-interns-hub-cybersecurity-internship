# Week 1 — Lab Setup, Linux and Networking Foundations

**18–22 October 2026.** I built a safe home lab and got comfortable with the Linux command line and core networking. Everything later in this internship runs on this lab.

## Tasks done

- Built a 3-VM VirtualBox lab on one NAT network (10.10.10.0/24): Kali Linux (attacker), Ubuntu (practice), Windows 10 (target). Recorded IPs and tested connectivity from every machine.
- Wrote 8 theory notes: CIA triad, SOC vs VAPT vs Incident Responder, OSI vs TCP/IP, IP/MAC/DNS/DHCP/ports, Linux file system and permissions, threat/vulnerability/risk/exploit, VM networking modes, legal and ethical basics (incl. IT Act 2000).
- Completed 8 TryHackMe rooms (Search Skills, Learning Cyber Security, Linux Fundamentals Part 1, What is Networking, Introductory Networking, Networking Concepts, Intro to LAN, Pyramid Of Pain).
- Cleared OverTheWire Bandit levels 0–10 over SSH, one writeup per level.
- Linux practice on Ubuntu: users, groups, a shared folder with 2770 + setgid permissions (verified: member could write, non-member got "Permission denied"), 30 commands documented with real terminal outputs.
- Drew the lab network map (draw.io) and built a 39-entry Linux cheat sheet.

## Tools

VirtualBox, Kali Linux, Ubuntu, Windows 10, TryHackMe, OverTheWire Bandit, draw.io — all free.

## Key numbers

| Item | Count |
|---|---|
| VMs in lab | 3 |
| Theory notes | 8 |
| TryHackMe rooms | 8 of 8 (100%) |
| Bandit levels | 0–10 (11 levels) |
| Writeups | 19 |
| Linux commands documented | 30 |
| Cheat sheet entries | 39 (minimum asked: 30) |

**Best lab finding:** Kali and Ubuntu could not ping Windows 10, but Windows could ping them. Windows Firewall blocks incoming ICMP echo by default — expected behaviour, not a fault. First lesson of the internship: check the firewall before blaming the network.

## Honest limitations

- Mistakes are recorded in the findings: a case-sensitive `grep` that found nothing, and a first `crontab` entry rejected with a "bad hour" error (both corrected and re-verified).
- No Bandit level passwords appear in any writeup or screenshot — password lines are covered.

## Folder structure (full submission)

```
Week 1/
├── Notes/          8 theory files
├── Writeups/       8 TryHackMe + 11 Bandit writeups
├── Findings/       Lab Setup, Linux Practice, Network Map, Bandit screenshots
├── Cheat Sheet/    Linux command cheat sheet (39 entries)
├── Week 1 Report / Presentation
└── README.md
```
