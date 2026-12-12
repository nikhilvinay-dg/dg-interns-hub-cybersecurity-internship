# DG Interns Hub — Cybersecurity Internship

Hi, I am **Nikhil Vinay**, a B.Sc. Forensic Science student (Semester 3) at **Kalinga University**. This repository documents my 8-week cybersecurity internship at **DG Interns Hub**.

- **Internship:** 15 October – 15 December 2026
- **Intern ID:** DG/15/Oct/Cyber/059
- **Domain:** Cybersecurity — SOC operations, detection engineering, and VAPT basics

I built everything in my own isolated VirtualBox lab (Kali Linux, Ubuntu, and Windows 10 VMs, plus deliberately vulnerable targets: DVWA, Metasploitable 2, and OWASP Juice Shop). I only attacked machines I own, used free tools only, and recorded honest results — mistakes, missed detections, and blocked tasks included. That honesty is the point of this repo: every number below comes from work I actually ran and screenshotted.

## The 8 weeks

| Week | Topic | Key work | Tools |
|---|---|---|---|
| [1](Week-1/README.md) | Lab Setup, Linux and Networking Foundations | 3-VM home lab on one NAT network, 30 Linux commands documented, Bandit levels 0–10, 8 TryHackMe rooms | VirtualBox, Kali, Ubuntu, Windows 10, TryHackMe, OverTheWire Bandit |
| [2](Week-2/README.md) | Network Traffic Analysis, Nmap and Windows Logging | Wireshark captures, 5 Nmap scans per VM, 6 Windows events generated, PowerShell 4625 hunting | Wireshark, Nmap, Event Viewer, PowerShell |
| [3](Week-3/README.md) | Linux Logs, Sysmon, auditd and Snort Setup | Sysmon + auditd endpoint logging, Snort 3 built from source, 4 custom rules incl. MITRE T1046 | Sysmon, auditd, Snort 3, LetsDefend |
| [4](Week-4/README.md) | SIEM in Practice: Splunk, Wazuh and Log Ingestion | Splunk index with 13,279 events, Wazuh manager + agent, Hydra attack detected, custom rule 100002 proven live | Splunk, Wazuh, Hydra, Nmap |
| [5](Week-5/README.md) | Phishing, Malware Triage, Threat Intelligence and Incident Response | 3 phishing samples analysed, EICAR triage, ATT&CK Navigator layer (15 techniques), Atomic Red Team tests, incident report | Atomic Red Team, ATT&CK Navigator, Hybrid Analysis, Any.Run |
| [6](Week-6/README.md) | Web Security and VAPT Basics | 6 confirmed DVWA findings (2 Critical), ZAP scan vs manual testing comparison, VAPT report | DVWA, Metasploitable 2, OWASP ZAP, Hydra, PortSwigger |
| [7](Week-7/README.md) | Burp Suite Web Application Testing | Proxy/CA setup, Juice Shop site map, 3 Repeater findings + Intruder brute force, gobuster discovery | Burp Suite Community, Juice Shop, gobuster, SecLists |
| [8](Week-8/README.md) | Network VAPT and Purple-Team Capstone | 30-port enumeration, Nessus scan, 2 root exploits, detect-my-own-attack, 2 new rules proven firing, 18-row coverage matrix | Nmap, Nessus Essentials, Metasploit, Snort, Wazuh |

## How to read this repo

Each week folder has its own README with the topic, tasks done, tools, key numbers, honest limitations, and the folder structure of the full submission (notes, writeups, findings, cheat sheets, report, presentation). The full documents and screenshots live in my internship submission folders; this repo is the structured summary and evidence index.

## Honest notes

- Some TryHackMe rooms already showed 100% complete on my account when I opened them in later weeks; the writeups say so plainly instead of claiming fresh completions.
- A few assigned items were blocked by paywalls or dead targets (LetsDefend premium course in Week 3, MITRE room in Week 5, TestPHP down in Week 7). They are recorded as not completed, with reasons — never worked around.
- Splunk was removed from my laptop after Week 4, so later detection work runs on Snort + Wazuh + Windows logs. No Splunk results are claimed after Week 4.
- No passwords, keys, session cookies, or personal data are in this repo. Lab credentials for deliberately vulnerable practice apps (DVWA, Metasploitable) are the public defaults everyone uses for those targets.

## What I learned overall

Attack and defence are the same skill seen from two sides. Writing a Snort rule taught me what a scan looks like; running the scan taught me why the rule missed it. The capstone (Week 8) closed the loop: I attacked my own lab, watched my own detection miss three times, wrote two new rules, and proved them firing on re-runs.
