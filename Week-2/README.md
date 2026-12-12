# Week 2 — Network Traffic Analysis, Nmap and Windows Logging

**24–30 October 2026.** I learned to read packets and Windows event logs, so that Week 3's endpoint and IDS work would make sense.

## Tasks done

- Wrote 8 theory notes: TCP handshake/teardown + flags, analyst view of DNS/HTTP/HTTPS/ARP/ICMP/SMB, Wireshark capture vs display filters, Nmap scan types, Windows basics, 15 key Security Event IDs, logon types, baselines for SOC analysts.
- Completed 6 TryHackMe rooms (Nmap, Live Host Discovery, Basic Port Scans, Windows Basics, Windows Fundamentals 1 and 2).
- Analysed 3 official Wireshark sample captures packet by packet (http.cap, dns.cap, dhcp.pcap).
- Hands-on: live Wireshark capture (31 packets — handshake, HTTP GET/200, DNS, ICMP), 5 Nmap scans against each VM (20 output files, SYN burst captured), all 6 target Windows events generated and screenshotted (4625, 4624, 4720, 4732, 7045, 1102 — cleared log last, after export), PowerShell `Get-WinEvent` export of 4625 events to CSV with per-account counts.
- Built 2 cheat sheets: 20 Wireshark filters, 15 Windows Event IDs.

## Tools

Wireshark, Nmap, Event Viewer, PowerShell, TryHackMe — all free.

## Key numbers

| Item | Count |
|---|---|
| Theory notes | 8 |
| TryHackMe rooms | 6 of 6 (100%) |
| Sample capture exercises | 3 |
| Hands-on tasks | 4 complete |
| Nmap output files | 20 |
| SYN burst capture | 2,005 packets, 1,000 SYNs |
| 4625 CSV export | 4 rows (Administrator 2, vboxuser 1, nosuchuser 1) |

**Best lab finding:** the same Nmap scan gave opposite results — Ubuntu answered with 1 open port (80, Apache), Windows answered nothing (all 1,000 ports filtered). The difference is the Windows Firewall dropping probes. Filtered is not down.

## Honest limitations

- First attempts failed and were redone, recorded honestly: an expired TryHackMe target gave a false all-filtered result; a capture taken while the Ubuntu VM was down was empty and discarded; DHCP had reassigned two VM IPs since Week 1, so I re-verified addresses before scanning.
- One 4625 failure in the export was not from my test attempts and its cause is unknown — recorded as unknown, not explained away.
- OS detection failed on both hosts, for different reasons, documented in the findings.

## Folder structure (full submission)

```
Week 2/
├── Notes/          8 theory files
├── Writeups/       6 TryHackMe + 3 capture exercise writeups
├── Findings/       Wireshark, Nmap, Windows Events, PowerShell Hunting
├── Captures/       PCAP + 20 Nmap -oN/-oX files + 3 sample captures
├── Cheat Sheets/   Wireshark filters (20) + Windows Event IDs (15)
├── Week 2 Report / Presentation
└── README.md
```
