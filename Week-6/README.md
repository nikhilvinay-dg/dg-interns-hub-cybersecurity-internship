# Week 6 — Web Security and VAPT Basics

**23–29 November 2026.** My first offensive week: VAPT methodology on deliberately vulnerable applications only (DVWA and Metasploitable 2) on an isolated VirtualBox host-only network — never exposed to the internet.

## Tasks done

- Wrote 9 theory notes: VA vs PT vs Red Team and VAPT phases, scope/Rules of Engagement with a template, OWASP Top 10, SQL injection, XSS and CSRF, command injection/LFI/RFI/file upload, authentication and session flaws, CVSS v3.1, tool comparison.
- Enumerated both targets with Nmap service/version scans.
- Ran OWASP ZAP spider + active scan against DVWA and exported the HTML report.
- Confirmed 6 vulnerabilities manually in DVWA, each with screenshots and a CVSS score: SQL Injection (all 5 users dumped), Reflected XSS, Stored XSS, Command Injection (uid=33 www-data), Unrestricted File Upload to RCE, and Brute Force with Hydra (password found, no lockout).
- Solved 2 PortSwigger SQL injection labs and completed the TryHackMe SQL Injection room.
- Wrote a 10-page VAPT report, an 8-slide presentation, a payloads file, a 14-row cheat sheet, and a scanner-vs-manual testing note.

## Tools

DVWA, Metasploitable 2, OWASP ZAP, Nmap, Hydra, PortSwigger Web Security Academy, TryHackMe — all free.

## Key numbers

| Item | Number |
|---|---|
| Metasploitable 2 open ports (top-ports scan) | 23 |
| ZAP spider / active scan | 132 URLs / 6,112 requests |
| ZAP alerts | 603 alerts, 17 types, **0 High** |
| Manual findings | 6 confirmed (CVSS 9.8, 9.8, 8.8, 7.5, 6.1, 6.1) |
| PortSwigger labs solved | 2 |
| VAPT report / presentation | 10 pages / 8 slides |

**Key lesson:** the scanner found 603 alerts and zero Highs, while manual testing confirmed two Criticals. The ZAP scan had lost the authenticated session, so its payloads hit the login wall. A scanner alone is not enough — verify by hand.

## Honest limitations

- The first ZAP scan (5,924 requests, 473 alerts) was lost when the Kali VM froze from RAM pressure; I re-ran the scan the same day and the report uses the re-scan.
- All manual findings are at DVWA security level **Low**. Repeating the key tests at Medium is the next step.
- The optional PortSwigger XSS labs were not attempted.
- One PortSwigger lab and the TryHackMe room already showed complete on my accounts when opened; the writeups state this.

## Folder structure (full submission)

```
Week 6/
├── Notes/          9 theory files
├── Writeups/       2 PortSwigger labs + TryHackMe SQL Injection room
├── Findings/       6 finding screenshots, ZAP HTML report, scanner-vs-manual note
├── Payloads/       payloads.txt (payload | vulnerability | level | result)
├── VAPT Report/    10-page report + 8-slide presentation
├── Cheat Sheet/    Vulnerability–payload–tool–fix table (14 rows)
└── README.md
```
