# Security Policy

> [!NOTE]
> **Project Status: Research Project (Unmaintained)** — Triage is an unmaintained open-source research project provided as-is for research and educational purposes. It is no longer actively developed or monitored, and no versions receive active security updates or patches.

The Triage project is kept public as an open-source reference. Please review the current support status below before reporting vulnerabilities.

---

## Supported Versions

Triage is unmaintained and no versions currently receive security updates or vulnerability patches.

| Version      | Supported   |
| :----------- | :---------- |
| All versions | Unsupported |

Users running Triage in any environment should evaluate and maintain forks independently.

---

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues, discussions, or pull requests.**

### Preferred Method: GitHub Private Vulnerability Reporting

If you have discovered a security vulnerability in Triage, the preferred and most secure reporting method is via GitHub's Private Vulnerability Reporting feature:

1. Navigate to the [Triage Security Advisories](https://github.com/algotyrnt/triage/security/advisories) page.
2. Click **"Report a vulnerability"**.
3. Fill out the advisory form with detailed reproduction steps, impact assessment, and any proof-of-concept (PoC) code or logs.

### Alternative Method: Direct Security Email

If you cannot report via GitHub, you can report vulnerabilities directly to the maintainers at:

```
security@algotyrnt.com
```

Please include:
- A clear description of the vulnerability and affected component (`engine`, `sdk/go`, `dashboard`, `docker image`).
- Detailed steps to reproduce the issue (sample payload, configuration, or environment setup).
- Potential impact and severity assessment (e.g., CVSS estimate).
- Any proposed mitigations or patch suggestions if available.

---

## Response Timeline & SLA

Because this project is no longer actively maintained or monitored, incoming vulnerability reports are not reviewed on a schedule, and no response SLA, investigation timeline, or security patches are guaranteed.

---

## Safe Harbor & Research Guidelines

We consider security research conducted in good faith to be authorized and protected under our safe harbor guidelines. When conducting research:
- Do not access, modify, or exfiltrate data belonging to other users or organizations.
- Do not perform Denial of Service (DoS) attacks against production or demo instances.
- Allow us reasonable time to resolve the issue before disclosing it publicly.
