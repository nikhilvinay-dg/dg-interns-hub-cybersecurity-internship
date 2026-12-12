# Week 7 — Burp Suite Web Application Testing

**30 November – 6 December 2026.** I learned Burp Suite properly: intercepting proxy, site mapping, Repeater proof-of-concept testing, Intruder brute force, and directory discovery — all in my isolated lab (DVWA + OWASP Juice Shop in Docker on Kali).

## Tasks done

- Wrote 8 theory notes: intercepting proxy and HTTPS interception, Burp modules, HTTP in depth, recon and mapping, directory discovery, Intruder attack types, broken access control and IDOR, anatomy of a professional finding.
- Solved 5 PortSwigger labs (access control ×2, authentication ×2, file path traversal ×1) and documented the TryHackMe Burp Suite: Repeater room.
- Task 1: installed Burp Suite Community, set up FoxyProxy and the PortSwigger CA certificate, intercepted and forwarded the DVWA login.
- Task 2: built the Juice Shop site map in Burp Target (API endpoints, parameters, cookies, stack identified).
- Task 3: confirmed 3 vulnerabilities with Repeater (SQL Injection — all 5 users dumped; Reflected XSS; Command Injection — uid=33 www-data) and ran 1 Intruder Sniper brute-force (admin password found from a 5-password list, no lockout; the correct password stood out by response length).
- Task 4: gobuster + SecLists directory discovery on Juice Shop and DVWA — found Juice Shop's hidden `/ftp` listing and DVWA's exposed `.git` folder and readable `php.ini`.
- Wrote a 15-page VAPT report, 10-slide presentation, and a 20-row HTTP header/status-code cheat sheet.

## Tools

Burp Suite Community Edition, OWASP Juice Shop (Docker), DVWA, gobuster, SecLists, PortSwigger, TryHackMe — all free.

## Key numbers

| Item | Number |
|---|---|
| Confirmed findings | 4 (CVSS 9.8, 9.8, 7.5, 6.1) |
| PortSwigger labs solved | 5 |
| Intruder run | 5 passwords, correct one found, no lockout |
| Discovery wordlist | SecLists common.txt, 4,750 words |
| VAPT report / presentation | 15 pages / 10 slides |
| Cheat sheet | 20 rows |

## Honest limitations

- **TestPHP (testphp.vulnweb.com) was down on 6 Dec 2026** — connection refused from Kali and from my host laptop — so no site map or findings are claimed for it. Task 2 is 1 of 2 targets.
- The optional OS command injection lab was started, then dropped by my choice to focus on the main tasks. It is not solved and not counted. The advanced extension was not done.
- Two PortSwigger labs were solved with Chrome DevTools instead of Burp, because Burp was not set up yet; the writeups state this. The TryHackMe Repeater room already showed 100% complete when I opened it.
- ffuf errored on every request (4,750 errors, 0 req/sec) even though curl to the same target worked; cause not identified. The task allows "ffuf or gobuster", so gobuster was used.
- Firefox does not send localhost traffic through the proxy, so Juice Shop was browsed on the lab IP — a small thing that cost real debugging time.

## Folder structure (full submission)

```
Week 7/
├── Notes/          8 theory files
├── Writeups/       5 PortSwigger labs + TryHackMe Repeater room
├── Findings/       Tasks 1–4 documents + Burp Screenshots (16)
├── VAPT Report/    15-page report + 10-slide presentation
├── Cheat Sheet/    HTTP header/status-code table (20 rows)
└── README.md
```
