# Week 5 — Phishing, Malware Triage, Threat Intelligence and Incident Response

**16–22 November 2026.** I worked like a Tier 1/2 analyst: investigated email threats from their headers, triaged a test malware file safely, mapped my internship's techniques to MITRE ATT&CK, ran controlled attack tests, and wrote a formal incident report.

## Tasks done

- Wrote 8 theory notes: NIST incident response lifecycle, phishing types and red flags, SPF/DKIM/DMARC, reading email headers, IOC vs IOA and Pyramid of Pain, ATT&CK vs Cyber Kill Chain, static vs dynamic malware analysis, incident report contents and severity.
- Completed 4 TryHackMe rooms (Cyber Kill Chain, Pyramid of Pain, Phishing Analysis Fundamentals, Intro to Cyber Threat Intel).
- Analysed 3 real phishing samples from raw .eml files (Brazilian brand impersonation, link-only, no attachments) — all 3 malicious, with a 15-entry defanged IOC table. Two samples share tooling, likely the same actor.
- Safe malware triage: EICAR test file on the Windows VM (Defender detection verified from Events 1116/1117), plus 2 public sandbox reports read myself (a stealer on Hybrid Analysis, Emotet on Any.Run). No live malware was ever downloaded or run.
- Built an ATT&CK Navigator layer of the techniques I had actually observed in Weeks 2–5.
- Ran 3 Atomic Red Team techniques in the Windows VM after a snapshot (encoded PowerShell T1059.001, new user T1136.001, scheduled tasks T1053.005), evidenced from Sysmon and the Security log, then cleaned up and verified.
- Wrote a 3-page incident report on the fake toll-fine phish (severity High, justified) and 2 cheat sheets (12-entry IOC table, 22-check phishing red-flag list).

## Tools

Atomic Red Team, MITRE ATT&CK Navigator, Hybrid Analysis, Any.Run, urlscan.io, VirusTotal, AbuseIPDB — all free. IOCs defanged in every document.

## Key numbers

| Item | Number |
|---|---|
| Phishing samples analysed | 3 — all malicious |
| IOC table | 15 defanged entries |
| TryHackMe rooms | 4 of 5 (see honest notes) |
| ATT&CK Navigator layer | 15 techniques (18 JSON entries) |
| Atomic techniques executed | 3 techniques, 4 test runs |
| Defender alerts for atomic tests | 0 — Sysmon + Security log caught all |
| Incident report | 3 pages, severity High |

## Honest limitations

- **The MITRE ATT&CK TryHackMe room was premium-blocked** (only Task 1 open). Recorded as not completed; I did not pay or work around it.
- One EICAR copy on the Desktop was still undetected when I checked — recorded as a negative, never claimed as detected. Sysmon also logged no file-create for the EICAR files (config include list, same lesson as Week 3).
- Defender raised **zero alerts for the atomic tests** — a real detection gap, documented as such. Its AMSI did block the Atomic installer script, which I kept as detection evidence.
- Splunk was no longer installed on my laptop by this week, so the SIEM-side counts for the atomic tests stayed pending; the events are safe in the VM's own logs.

## Folder structure (full submission)

```
Week 5/
├── Notes/            8 theory files
├── Writeups/         4 TryHackMe room writeups
├── Findings/         Tasks 1–4 findings + Navigator JSON + screenshots
├── Incident Report/  Task 5 incident report (3 pages)
├── Cheat Sheet/      IOC table (12) + phishing red-flag checklist (22)
├── Week 5 Report / Presentation
└── README.md
```
