<div align="center">

# ShinThink

**Cybersecurity Analysis · Vulnerability Research · Threat Intelligence**

<a href="https://github.com/shinthink"><img src="https://img.shields.io/github/followers/shinthink?label=Follow&style=social" alt="Follow on GitHub"></a>

</div>

---

### About

Security analyst working on **vulnerability analysis**, **threat intelligence**, and **defensive research** for web applications and CMS platforms. I study root causes, assess real-world impact, and publish coordinated-disclosure write-ups that help defenders understand the risk and prioritize remediation.

### Focus Areas

| Area | What it covers |
|---|---|
| **Vulnerability analysis** | Root-cause review of web application and CMS code, severity assessment, remediation guidance |
| **Threat intelligence** | CVE tracking, active-threat signals, attacker tradecraft, advisory analysis |
| **Detection engineering** | Turning findings into detection rules, audit checklists, and hardening baselines |
| **Secure code review** | Source-level review of authentication, authorization, and input handling |

### Languages

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white" alt="PHP">
  <img src="https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white" alt="C">
  <img src="https://img.shields.io/badge/Shell-4EAA25?style=flat-square&logo=gnubash&logoColor=white" alt="Shell">
  <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go">
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
</p>

### Analysis Stack

<p>
  <img src="https://img.shields.io/badge/Burp_Suite-FF6633?style=flat-square&logo=burpsuite&logoColor=white" alt="Burp Suite">
  <img src="https://img.shields.io/badge/Ghidra-FF0000?style=flat-square&logoColor=white" alt="Ghidra">
  <img src="https://img.shields.io/badge/Wireshark-1679A7?style=flat-square&logo=wireshark&logoColor=white" alt="Wireshark">
  <img src="https://img.shields.io/badge/nmap-004065?style=flat-square&logoColor=white" alt="nmap">
  <img src="https://img.shields.io/badge/Semgrep-0B7285?style=flat-square&logoColor=white" alt="Semgrep">
  <img src="https://img.shields.io/badge/YARA-333333?style=flat-square&logoColor=white" alt="YARA">
  <img src="https://img.shields.io/badge/Suricata-C8102E?style=flat-square&logoColor=white" alt="Suricata">
  <img src="https://img.shields.io/badge/Elastic-005571?style=flat-square&logo=elastic&logoColor=white" alt="Elastic">
</p>

---

### How I Triage

Findings are ranked by real-world risk, not by scanner noise — an actively targeted issue outranks a higher CVSS score with no activity.

```python
"""triage.py — rank findings by risk, not by noise."""

from dataclasses import dataclass


@dataclass
class Finding:
    id: str
    title: str
    cvss: float
    kev_listed: bool = False   # present in CISA KEV catalog
    epss: float = 0.0          # EPSS score: probability of real-world attack activity


def triage(findings: list[Finding]) -> list[Finding]:
    """Order work by risk: KEV listing first, then CVSS, then EPSS."""
    return sorted(
        findings,
        key=lambda f: (-int(f.kev_listed), -f.cvss, -f.epss),
    )
```

---

<div align="center">

<sub>Write-ups are published for defensive and educational purposes. Vulnerabilities are reported through coordinated disclosure, with root cause, impact, and remediation guidance.</sub>

</div>
