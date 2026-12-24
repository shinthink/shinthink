<p align="center">
  <img src="assets/mascot.gif" width="80">
</p>

<div align="center">
  <pre>
     _     _       _   _     _       _    
 ___| |__ (_)_ __ | |_| |__ (_)_ __ | | __
/ __| '_ \| | '_ \| __| '_ \| | '_ \| |/ /
\__ \ | | | | | | | |_| | | | | | | |   < 
|___/_| |_|_|_| |_|\__|_| |_|_|_| |_|_|\_\
  </pre>
</div>

<h4 align="center">Cybersecurity Analysis  ·  Vulnerability Research  ·  Threat Intelligence</h4>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=shinthink&color=555555&style=flat-square" alt="Views">
  <a href="https://github.com/shinthink"><img src="https://img.shields.io/github/followers/shinthink?label=Follow&style=social"></a>
</p>

---

<div align="center">

### About

Security analyst working on **vulnerability analysis**, **threat intelligence**, and **defensive research** for web applications and CMS platforms. I study root causes, assess real-world impact, and publish coordinated-disclosure write-ups that help defenders understand the risk and prioritize remediation.

### What I Work On

| Area | Focus |
|---|---|
| **Vulnerability analysis** | Root-cause review of web apps & CMS code, severity assessment, remediation guidance |
| **Threat intelligence** | CVE tracking, exploitation signals, attacker tradecraft, advisory analysis |
| **Detection engineering** | Turning findings into detection rules, audit checklists, and hardening baselines |
| **Secure code review** | Source-level review of authentication, authorization, and input handling |

### Languages

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
<img src="https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white">
<img src="https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white">
<img src="https://img.shields.io/badge/Shell-4EAA25?style=flat-square&logo=gnubash&logoColor=white">
<img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white">
<img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white">
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white">

### Analysis Stack

<img src="https://img.shields.io/badge/Burp_Suite-FF6633?style=flat-square&logo=burpsuite&logoColor=white">
<img src="https://img.shields.io/badge/Ghidra-FF0000?style=flat-square&logo=ghidra&logoColor=white">
<img src="https://img.shields.io/badge/Wireshark-1679A7?style=flat-square&logo=wireshark&logoColor=white">
<img src="https://img.shields.io/badge/nmap-004065?style=flat-square&logo=nmap&logoColor=white">
<img src="https://img.shields.io/badge/Semgrep-0B7285?style=flat-square&logoColor=white">
<img src="https://img.shields.io/badge/YARA-333333?style=flat-square&logoColor=white">
<img src="https://img.shields.io/badge/Suricata-C8102E?style=flat-square&logoColor=white">
<img src="https://img.shields.io/badge/Elastic-005571?style=flat-square&logo=elastic&logoColor=white">

</div>

---

```python
"""triage.py — rank findings by risk, not by noise."""

from dataclasses import dataclass


@dataclass
class Finding:
    id: str
    title: str
    cvss: float
    known_exploited: bool = False  # CISA KEV / vendor advisory signal
    epss: float = 0.0              # probability of exploitation in the wild


def triage(findings: list[Finding]) -> list[Finding]:
    """Order work by real-world risk: exploitation signal first, then severity."""
    return sorted(
        findings,
        key=lambda f: (f.known_exploited, f.cvss, f.epss),
        reverse=True,
    )
```

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-shinthink-181717?style=for-the-badge&logo=github)](https://github.com/shinthink)

<p>
  <sub>Analysis and write-ups are published for defensive and educational purposes. Vulnerabilities are reported through coordinated disclosure; no weaponized code is published.</sub>
</p>

</div>
