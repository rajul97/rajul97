<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark-v2.svg">
  <img src="assets/banner-light-v2.svg" width="100%" alt="Rajul Gupta, CompTIA Security+ certified MSc student in London, open to junior SOC roles. MITRE ATT&CK tactics with the techniques covered in my labs highlighted: T1190 and T1566 initial access, T1059 execution, T1110 credential access, T1046 discovery and T1498 impact.">
</picture>

# Junior SOC analyst candidate in London

I'm Rajul, a CompTIA Security+ certified MSc Cybersecurity and Digital Forensics student at the University of Wales Trinity Saint David in London. I run a home SOC lab where I attack my own machines from Kali Linux and write the Wazuh rules and Splunk searches that catch those attacks. My dissertation measures how much tuning cuts false positives in Microsoft Sentinel identity detections.

> [!NOTE]
> I'm looking for Junior SOC Analyst, SOC Analyst (L1) or Junior Cyber Security Analyst roles in London, hybrid or remote across the UK. I have the right to work in the UK.

[Portfolio](https://rajul97.github.io/) · [LinkedIn](https://linkedin.com/in/rajulgupta-cybersecurity/) · [Email](mailto:rajul.gupta.security@gmail.com) · [3D portfolio](https://rajul97.github.io/london-ghost-signal/)

## Three projects worth your time

### [Home SOC Lab](https://github.com/rajul97/home-soc-lab): five attacks, each one detected

I ran five attacks from Kali against Metasploitable 2 and DVWA, then checked what Wazuh actually caught. Built-in rules fired on every failed login but never said "brute force", so I wrote four custom parent rules that turn hundreds of single events into one alert with a clear name. Wazuh forwards everything to Splunk, where a five-panel dashboard shows alert trends, source IPs and the rules that fire most.

```mermaid
flowchart LR
    K[Kali Linux<br/>attacker] -->|Nmap, Hydra,<br/>Metasploit, SQLMap| T[Metasploitable 2<br/>+ DVWA]
    T -->|logs| W[Wazuh manager<br/>4 custom rules]
    H[Windows 11 host<br/>Wazuh agent] -->|logs| W
    W -->|syslog| S[Splunk<br/>5-panel dashboard]
```

| Tactic | Technique | How I simulated it | What caught it |
|---|---|---|---|
| Discovery | [T1046](https://attack.mitre.org/techniques/T1046/) Network service discovery | Nmap SYN scan | Wazuh rule 100002, level 8 |
| Credential access | [T1110.001](https://attack.mitre.org/techniques/T1110/001/) Password guessing | Hydra against SSH and FTP | Rules 100001 and 100003, level 10 |
| Initial access | [T1190](https://attack.mitre.org/techniques/T1190/) Exploit public-facing application | vsftpd 2.3.4 backdoor, SQL injection on DVWA | Rule 100004 (root login, level 12) and web attack events |

### [ThreatIQ](https://github.com/rajul97/ThreatIQ): IOC triage in one step

Checking one suspicious IP normally means five browser tabs. ThreatIQ takes an IP, domain, URL, file hash or raw log line, queries 10 threat-intel sources in parallel (VirusTotal, AbuseIPDB, GreyNoise, OTX and others), maps what it finds to MITRE ATT&CK, drafts Sigma rules and writes a PDF report. It's a Flask app with JWT login, account lockout and rate limiting, and it's still in development.

### [Phishing email analysis](https://github.com/rajul97/task2-phishing-email-analysis): a full investigation

A PayPal look-alike email from `paypa1.com`, traced through failed SPF, DKIM and DMARC checks and a mismatched sending IP. The write-up ends with the IOCs, a verdict and the response steps a SOC would take.

More: [SecureLab Lite](https://github.com/rajul97/SecureLab-Lite-1) (found SSH accepting passwords, hardened it, proved the fix with a re-scan) · [Network Traffic Analyzer](https://github.com/rajul97/Network-Traffic-Analyzer) (SYN flood and port scan detection with Scapy) · [MFA Auth System](https://github.com/rajul97/MFA) (TOTP with backup codes and rate limiting)

## What I'm working on now

- My dissertation, on reducing false positives in Microsoft Sentinel identity detection rules. I'm comparing Microsoft's out-of-the-box analytics rules with tuned versions for Microsoft Entra ID attacks on the same stored logs, using normal sign-ins and controlled password spraying against my own test accounts. I'll measure precision, recall, F1-score, false positives per day and mean time to detect. No results yet.
- Studying for Microsoft SC-200 and working through the TryHackMe SOC Level 1 path.
- Building an enterprise network lab secured with a Check Point gateway, with firewall policies, IPS, Identity Awareness and Active Directory behind it.

## Something I learned the hard way

The first time I scanned my lab with Nmap, Wazuh raised hundreds of alerts for that one scan. Every alert was correct, and none of them helped, because nobody can read hundreds of alerts about the same event. That's why my custom rules group the noise into one alert with a name an analyst can act on.

<a href="https://rajul97.github.io/london-ghost-signal/"><img src="https://raw.githubusercontent.com/rajul97/london-ghost-signal/main/img/og.jpg" width="100%" alt="London: Ghost Signal, my portfolio as a 3D game. A rainy night-time London street where each building opens one of my projects."></a>

My portfolio is also a game. Walk a rainy London street at night, open a case file in each building, and try the alert triage drill: five SIEM alerts, and you decide which are real. The skills terminal takes real commands too. [Play London: Ghost Signal](https://rajul97.github.io/london-ghost-signal/), or use its plain view if you're short on time.

## Skills

| Area | Tools and techniques |
|---|---|
| Detection and monitoring | Splunk (SPL, dashboards), Wazuh, Microsoft Sentinel and KQL, Wireshark, custom detection rules, alert triage, Sigma, MITRE ATT&CK |
| Offensive testing | Kali Linux, Nmap, Metasploit, Hydra, SQLMap, Burp Suite |
| Identity and access | SailPoint, Active Directory, Group Policy, MFA, RBAC |
| Networks and cloud | Check Point (Gaia, SmartConsole), firewalls, DNS and DHCP, Google Cloud, AWS, Azure, Docker |
| Programming | Python, JavaScript, React Native, SQL, Bash |

## Experience

| When | Role | What I did |
|---|---|---|
| May 2026 to now | Customer Assistant (part-time), Tesco, London | Alongside my MSc |
| Jul to Sep 2025 | Associate Security Consultant (intern), Seth Champaran House, remote | Found and documented vulnerabilities in client-facing web infrastructure, wrote security documentation and applied baseline hardening |
| Apr to Jun 2025 | Associate Security Consultant (intern), Diaas, remote | SailPoint access reviews and role assignments, user and Group Policy administration in Windows Server and Active Directory, MFA and RBAC policies, OSINT for threat modelling |
| Feb to Aug 2024 | Frontend Developer, WebMobril Gaming Studioz | React Native apps on Firebase and Google Cloud, DNS changes and live deployments |
| Jul to Dec 2023 | Data Associate, Relay Human Cloud | Data filtering, Excel reporting and lead analytics |

## Education

| When | Qualification |
|---|---|
| Feb 2026 to now | MSc Cybersecurity and Digital Forensics, University of Wales Trinity Saint David, London |
| 2019 to 2023 | B.Tech Computer Science (Cloud Technology and Information Security), Medicaps University, grade 7.70 |

## Certifications

CompTIA Security+ (Dec 2026), KQL 101 (KC7 Foundation) and Fortinet Certified Associate in Cybersecurity, plus seven more.

<details>
<summary>All 10 certifications</summary>

| Year | Certification | Issuer |
|---|---|---|
| 2026 | CompTIA Security+ (valid to Dec 2029) | CompTIA |
| 2026 | KQL 101 | KC7 Foundation |
| 2026 | Fortinet Certified Associate in Cybersecurity | Fortinet |
| 2026 | Introduction to Critical Infrastructure Protection | OPSWAT Academy |
| 2026 | Docker Foundations Professional Certificate | Docker, Inc. |
| 2026 | Cisco Network Security: Core Security Concepts | LinkedIn Learning |
| 2025 | Executive Certification in Cyber Security and Ethical Hacking | iHUB DivyaSampark, IIT Roorkee |
| 2025 | Junior Cybersecurity Analyst Career Path | Cisco |
| 2025 | Google Cloud Cybersecurity Certificate | Google |
| 2025 | Cybersecurity Fundamentals | IBM |

Credential IDs are on [LinkedIn](https://linkedin.com/in/rajulgupta-cybersecurity/) and my [portfolio](https://rajul97.github.io/#certs).

</details>

## Outside the lab

In 2026 I went to Cyberscape in Kingston and the TryHackMe AI Odyssey CTF in London. I was a state-level karate champion, and I speak English (C1) and Hindi.

Email or LinkedIn is the quickest way to reach me. I'm in London and happy to interview in person or online.
