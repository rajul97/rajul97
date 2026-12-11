<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" width="100%" alt="Rajul Gupta, SOC analyst in London. MITRE ATT&CK tactics with the techniques covered in my labs highlighted: T1190 and T1566 initial access, T1059 execution, T1110 credential access, T1046 discovery and T1498 impact.">
</picture>

# SOC analyst in London: threat detection, SIEM and incident response

I'm Rajul. I run a small SOC at home: Kali Linux on one side, Wazuh and Splunk on the other. I attack my own machines, then write the Wazuh rules and Splunk searches that catch those attacks. I'm doing an MSc in Cybersecurity and Digital Forensics at the University of Wales Trinity Saint David in London.

I came to security from software. In 2024 I was shipping React Native apps on Firebase and Google Cloud, so I know how the applications I'm now defending get built and deployed.

I'm looking for SOC Analyst, Security Analyst or Cloud Security roles in the UK, and I have the right to work here.

[Portfolio](https://rajul97.github.io/) · [3D portfolio](https://rajul97.github.io/london-ghost-signal/) · [LinkedIn](https://linkedin.com/in/rajul-gupta-5b87a0188/) · [Email](mailto:rajulgupta97@gmail.com) · [Stack Overflow](https://stackoverflow.com/users/29157714/rajul-gupta)

## What I'm working on now

- Finishing my MSc at UWTSD London, with blue-team exercises, CTFs and forensics coursework.
- Improving [ThreatIQ](https://github.com/rajul97/ThreatIQ), my threat-intel tool. Next on the list are Docker deployment, STIX export and tests for the IOC extractor.
- Planning the next round of my home lab: Sysmon on a Windows victim, so I can practise detecting credential dumping (T1003).
- Recent certifications: Fortinet Certified Associate in Cybersecurity and OPSWAT Critical Infrastructure Protection (both March 2026).

## Featured security projects

| Project | What it shows | Built with |
|---|---|---|
| [ThreatIQ](https://github.com/rajul97/ThreatIQ) | Paste an IP, hash or log line and get enrichment from 10 threat-intel feeds, MITRE ATT&CK mapping, Sigma rules and a PDF report | Python, Flask, Claude API, JWT, SQLite |
| [Home SOC Lab](https://github.com/rajul97/home-soc-lab) | Five attacks from Kali, each detected by Wazuh and investigated in Splunk, with four custom rules and a dashboard | Wazuh, Splunk, Metasploit, Hydra, SQLMap |
| [SecureLab Lite](https://github.com/rajul97/SecureLab-Lite-1) | I found SSH accepting passwords, hardened Ubuntu and Windows 10, then proved the fix with a second scan | VMware, Nmap, Linux and Windows hardening |
| [Phishing email analysis](https://github.com/rajul97/task2-phishing-email-analysis) | A PayPal look-alike email traced through failed SPF, DKIM and DMARC checks, with IOCs and response steps | Email headers, MXToolbox |
| [Network Traffic Analyzer](https://github.com/rajul97/Network-Traffic-Analyzer) | A small intrusion detector that flags SYN floods and port scans from live traffic | Python, Scapy |
| [MFA Auth System](https://github.com/rajul97/MFA) | TOTP login with QR enrolment, backup codes, rate limiting and an audit log | Python, pyotp |

## Something I learned the hard way

The first time I scanned my lab with Nmap, Wazuh raised more than 660 alerts for that one scan. Every alert was correct, and none of them helped, because an analyst can't read 660 alerts about the same event. So I wrote parent rules that group the noise into one alert with a clear name, like "SSH Brute Force Attack Detected" in place of hundreds of separate failed logins. Since then I judge a rule by whether someone could act on it at 3am.

<a href="https://rajul97.github.io/london-ghost-signal/"><img src="https://raw.githubusercontent.com/rajul97/london-ghost-signal/main/img/og.jpg" width="100%" alt="London: Ghost Signal, my portfolio as a 3D game. A rainy night-time London street where each building opens one of my projects."></a>

I also turned my portfolio into a game. You walk a rainy London street at night and go into buildings to open each project. If you'd rather skim, there's a plain mode too: [play London: Ghost Signal](https://rajul97.github.io/london-ghost-signal/).

## Skills

| Area | Tools and techniques |
|---|---|
| Detection and monitoring | Wazuh, Splunk (SPL and dashboards), Wireshark, custom detection rules, alert triage, MITRE ATT&CK mapping, Sigma |
| Offensive testing | Kali Linux, Nmap, Metasploit, Hydra, SQLMap, Burp Suite, Nessus |
| Identity and access | SailPoint IAM, Active Directory, MFA, RBAC, Zero Trust |
| Cloud and infrastructure | AWS, Azure, Google Cloud, Firebase, Docker, Linux hardening |
| Frameworks | NIST CSF, ISO 27001, OWASP Top 10, UK GDPR, Cyber Essentials |
| Programming | Python, JavaScript, React Native, SQL, Bash |

## Experience

| When | Role | What I did |
|---|---|---|
| 2026 to now | MSc Cybersecurity and Digital Forensics, UWTSD London | Blue-team exercises, CTFs, threat intelligence, digital forensics and malware analysis |
| Jul to Sep 2025 | Associate Security Consultant (intern), Seth Champaran House | Vulnerability assessments and VAPT on client web infrastructure, plus system hardening |
| Apr to Jun 2025 | Associate Security Consultant (intern), Diaas | SailPoint access reviews, MFA and RBAC rollout, Zero Trust design, threat modelling and OSINT |
| Feb to Aug 2024 | Frontend Developer, WebMobril Gaming Studioz | React Native apps on Firebase and GCP, DNS changes and live deployments |
| Jul to Dec 2023 | Data Associate, Relay Human Cloud | Data filtering, Excel reporting and lead analytics |

## Certifications

I hold 19. My [portfolio](https://rajul97.github.io/#certs) lists credential IDs where the issuer gives one.

| Year | Certification | Issuer |
|---|---|---|
| 2026 | Fortinet Certified Associate in Cybersecurity | Fortinet |
| 2026 | Introduction to Critical Infrastructure Protection | OPSWAT Academy |
| 2026 | ACT Security e-Learning | NaCTSO, Counter Terrorism Policing and SIA |
| 2026 | Docker Foundations Professional Certificate | Docker, Inc. |
| 2026 | Learning Docker | LinkedIn Learning |
| 2026 | Cisco Network Security: Core Security Concepts | LinkedIn Learning |
| 2026 | Advanced Cybersecurity Techniques | Learnbay |
| 2026 | Cybersecurity and Information Security Essentials | Learnbay |
| 2025 | Executive Certification in Cyber Security and Ethical Hacking | iHUB DivyaSampark, IIT Roorkee |
| 2025 | Ethical Hacking and Penetration Testing Module | Learnbay |
| 2025 | Junior Cybersecurity Analyst Career Path | Cisco |
| 2025 | Ethical Hacker | Cisco |
| 2025 | Google Cloud Cybersecurity Certificate | Google |
| 2025 | The Basics of Google Cloud Compute | Google |
| 2025 | Networking Fundamentals on Google Cloud | Google |
| 2025 | Protect Sensitive Data with Data Loss Prevention | Google |
| 2025 | Cybersecurity Fundamentals | IBM |
| 2025 | Network Security | The Open University |
| 2025 | EF SET English Certificate, C1 Advanced (70/100) | EF SET |

## Outside security

I was a state-level karate champion. I speak English (C1) and Hindi.

## Get in touch

Email or LinkedIn is the quickest way to reach me. I'm in London and happy to interview in person or online.

<sub>Profile views: <img src="https://komarev.com/ghpvc/?username=rajul97&style=flat-square&color=F5B400&label=views" alt="Profile view count" height="16"></sub>
