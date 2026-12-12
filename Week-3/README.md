# Week 3 — Linux Logs, Sysmon, auditd and Snort Setup

**2–6 November 2026.** I collected the logs that show what a machine actually did: Sysmon on Windows, auditd on Linux, and Snort watching the network with rules I wrote myself.

## Tasks done

- Wrote 10 theory notes: EDR, Sysmon vs Windows Event Logs, auditd vs syslog, Snort IDS/IPS, Snort rule structure, signature vs anomaly detection, MITRE ATT&CK T1046, log source comparison, key Linux log files, log ingestion to SIEM.
- Completed 4 TryHackMe rooms (Linux Logging for SOC, Intro to Logs, Intro to Log Analysis, Snort) and 5 of 6 LetsDefend courses (39 writeups).
- Installed Sysmon v15.22 with the SwiftOnSecurity config and found all 4 target events (Event IDs 1, 3, 11 — including why a .txt file was NOT logged: the config's FileCreate list is include-only).
- Installed auditd, added a watch rule, and found the execution events with `ausearch`.
- Built Snort 3.12.4.0 from source (apt had no package), wrote 4 rules (ICMP ping, SSH attempt, HTTP traffic, MITRE T1046 SYN scan), tested with real traffic from Kali.
- Built a 15-entry cheat sheet (Windows Security, Sysmon, auditd, Snort).

## Tools

Sysmon + SwiftOnSecurity config, auditd/ausearch, Snort 3.12.4.0 (built from source), Nmap, TryHackMe, LetsDefend — all free.

## Key numbers

| Item | Count |
|---|---|
| Theory notes | 10 |
| TryHackMe rooms | 4 of 4 (100%) |
| LetsDefend courses | 5 of 6 |
| Writeups | 43 |
| Snort rules written | 4 (sids 1000001–1000004) |
| Snort console test | 16 alerts flushed (8 ICMP + 8 HTTP) |
| Report / presentation | 16 pages / 13 slides |

**Best lab finding:** I typed a password on a PowerShell command line and Sysmon wrote it into the log in plaintext, in the CommandLine field. A standard Windows log says a user was created; Sysmon shows the exact command, password included. That is the whole reason endpoint logging matters.

## Honest limitations

- **LetsDefend "Incident Response on Linux" not completed** — the task doc lists it as free, but the platform gates it behind premium. I did not work around the paywall; 5 of 6 courses done.
- **My T1046 Snort rule (sid 1000004) fired 0 alerts** against a real Nmap SYN scan. Root cause found: the rule source `$EXTERNAL_NET` means "not in HOME_NET", and my Kali attacker is inside HOME_NET, so it can never match. I left the rule as written and documented the no-alert result. (This gap comes back in Week 8, where I fix it.)
- Snort build failed at 26% on an OpenSSL mismatch before `-fpermissive` fixed it; a blank Snort console turned out to be output buffering, not no detection — 16 alerts appeared when the process stopped.

## Folder structure (full submission)

```
Week 3/
├── Notes/          10 theory files
├── Writeups/       4 TryHackMe + 39 LetsDefend writeups
├── Findings/       Sysmon Events, auditd, Snort Setup, Snort Alerts
├── Cheat Sheet/    15 entries
├── Snort Rules/    local.rules (4 rules)
├── Week 3 Report / Presentation
└── README.md
```
