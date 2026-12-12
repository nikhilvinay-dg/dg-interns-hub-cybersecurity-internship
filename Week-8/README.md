# Week 8 — Network VAPT and Purple-Team Capstone

**7–13 December 2026.** The final week combined both sides: pentest a vulnerable host, then detect my own attacks with the SOC tools I built in Weeks 3–4, close the gaps, and prove the fixes.

## Tasks done

- Wrote 9 theory notes: PTES methodology, Nmap NSE enumeration, Metasploit architecture, scanning vs exploitation, Linux privilege-escalation concepts, password attacks, purple teaming, reporting for two audiences, ATT&CK mapping of the capstone.
- Documented 5 TryHackMe rooms (Nmap, Live Host Discovery, Basic Port Scans, Metasploit Introduction, Vulnversity).
- **Task 1 — Enumeration:** full `nmap -sV -sC -p-` scan of Metasploitable 2 with a per-service suspected-CVE and Metasploit-module table.
- **Task 2 — Vulnerability scan:** Nessus Essentials scan compared against my manual table, with differences and false positives documented.
- **Task 3 — Controlled exploitation:** two Metasploit exploits to root (vsftpd 2.3.4 backdoor → Meterpreter; Samba usermap_script → shell), proof with `id` and `hostname`, snapshot restored after.
- **Task 4 — Purple-team detection:** repeated attack steps against my defended lab (Nmap scan, Hydra SSH brute force, Atomic Red Team user creation) and recorded exactly what Snort, Wazuh, Sysmon, and Windows logs saw — and missed.
- **Task 5 — Close the gaps:** wrote 2 new detection rules and proved both firing on re-runs.
- **Task 6 — Coverage matrix:** 18-row Attack Step → ATT&CK → Telemetry → Alert Seen? → Gap table.
- **Task 7 — Capstone package:** 15-page report (attack findings with CVSS, detection, lessons + 90-day roadmap), 12-slide presentation, and this repository.

## Tools

Nmap, Nessus Essentials, Metasploit Framework, Snort 3, Wazuh, Sysmon, Hydra, Atomic Red Team — all free. Snapshots before every attack phase; vulnerable VMs on isolated networks only.

## Key numbers

| Item | Number |
|---|---|
| Open ports (full scan, 214.62 s) | 30 — incl. distccd 3632 my Week 6 top-ports scan missed |
| Nessus findings | 10 Critical / 6 High / 25 Medium / 8 Low / 140 Info |
| Exploits to root | 2 (both CVSS 9.8) |
| Purple-team attacks | 3, with 3 gaps found |
| New rules proven firing | Snort sid 1000005, Wazuh rule 100003 (level 12) |
| Coverage matrix | 18 rows, honest Yes/No |

**The three gaps:** my Week 3 T1046 Snort rule stayed silent (attacker inside HOME_NET — the Week 3 root cause, finally fixed with rule 1000005); my Week 4 custom Wazuh rule 100002 was shadowed by the built-in brute-force rule (fixed with level-12 rule 100003); and the first Atomic test was missed because the Windows agent had lost its network (APIPA address) — after the fix, Wazuh rule 60109 caught the re-run.

## Honest limitations

- Splunk is no longer installed on my laptop (removed after Week 4); detection is Snort + Wazuh + Windows logs. No Splunk results claimed.
- Nessus Essentials blocks report export, so scan evidence is screenshots described in words. Nessus also did not name the vsftpd/Samba backdoors in its top list — the scanner-vs-manual lesson from Week 6 again.
- Four TryHackMe rooms already showed 100% complete on my account when opened; each writeup states this. Metasploit Introduction was completed on 11 December 2026.
- All attacks were on my own isolated lab VMs only, with snapshots, cleanup verified, and no destructive actions or live malware.

## Folder structure (full submission)

```
Week 8/
├── Notes/          9 theory files
├── Writeups/       5 TryHackMe room writeups
├── Findings/       Tasks 1–5 findings documents
├── Detections/     Snort Rule 1000005 + Wazuh Rule 100003 (with logic comments)
├── Cheat Sheet/    Task 6 detection coverage matrix (18 rows)
├── Capstone/       15-page capstone report + 12-slide presentation
└── README.md
```
