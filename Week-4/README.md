# Week 4 — SIEM in Practice: Splunk, Wazuh and Log Ingestion

**9–15 November 2026.** I ingested endpoint and network logs into two free SIEMs, searched them, attacked my own lab, and turned the attacks into alerts.

## Tasks done

- Wrote 8 theory notes: what a SIEM is, ingestion methods (Splunk Universal Forwarder vs Wazuh agent), SPL basics, Wazuh architecture/decoders/rules, true/false positives and alert fatigue, detection logic from a TTP (brute force, MITRE T1110), correlation/thresholds/baselines, SOC tiers and alert lifecycle.
- Completed 2 TryHackMe rooms at 100% (Introduction to SIEM, Splunk: Exploring SPL).
- Installed Splunk Enterprise, created the `lab` index, forwarded Windows Security + Sysmon logs and Ubuntu auth.log into it.
- Installed Wazuh (manager, indexer, dashboard) on Ubuntu, enrolled the Windows agent, enabled file integrity monitoring and caught a test-file change.
- Attack-to-alert: Hydra SSH brute force and an Nmap SYN scan from Kali against my own VMs; found the brute force in both SIEMs.
- Wrote 5 SPL detection searches, saved 2 as hourly scheduled alerts, built a 4-panel dashboard, and wrote custom Wazuh rule 100002 (SSH brute force) — proven firing live.
- Triaged 3 alerts (who/what/when/where/why) and built SPL + alert-triage cheat sheets.

## Tools

Splunk Enterprise (free), Wazuh, Hydra, Nmap, TryHackMe — all free.

## Key numbers

| Item | Number |
|---|---|
| Events in Splunk index=lab | 13,279 (Sysmon 8,202 / Security 4,975 / linux_secure 102) |
| TryHackMe rooms | 2, both 100% |
| SPL searches / scheduled alerts / dashboard panels | 5 / 2 / 4 |
| Hydra tries per run | 20, 0 valid passwords |
| Splunk "Failed password" events | 42 |
| Wazuh auth failures (rule 5760) | 71 |
| Custom rule 100002 | 1 live hit, level 10, 14 Nov 19:21:03 UTC |
| FIM alert | 1 (test file modified) |

## Honest limitations

- **The Nmap SYN scan left no trace in the SIEM.** A half-open scan writes nothing to host logs, and there was no network sensor on the target. Recorded as a real detection gap — this is exactly what Snort covers in Weeks 3 and 8.
- The Ubuntu host is the Wazuh manager, so it cannot also run the Wazuh agent (package conflict by design); it is monitored through Filebeat instead.
- The Splunk Add-on for Sysmon was not installed, so some fields were blank or prefixed in search results — documented, not hidden.
- Splunk scheduled alerts only run while the Enterprise trial licence is active.

## Folder structure (full submission)

```
Week 4/
├── Notes/          8 theory files
├── Writeups/       2 TryHackMe room writeups
├── Findings/       Tasks 1–4 findings + triage notes
├── Detections/     5 SPL searches, 2 alerts, dashboard, custom-rule-100002.xml
├── Cheat Sheet/    SPL commands (18) + SIEM alerts (12)
├── Week 4 Report / Presentation
└── README.md
```
