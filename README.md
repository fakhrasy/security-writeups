# Security Writeups

[![Focus](https://img.shields.io/badge/Focus-Web%20Application%20Security-cc2222?style=flat-square&logo=shield&logoColor=white)](https://github.com/fakhrasy)
[![Tools](https://img.shields.io/badge/Tools-Burp%20Suite%20%7C%20Kali%20Linux-1a1a2e?style=flat-square&logo=kalilinux&logoColor=white)](https://github.com/fakhrasy)
[![Method](https://img.shields.io/badge/Method-OWASP%20Top%2010-f5c542?style=flat-square&logo=owasp&logoColor=black)](https://owasp.org/Top10/)


![Security Writeups preview — SQL injection, brute force, OWASP checklist](docs/preview.svg)

Web application security notes, case studies, and checklists by **Fakhri Rasyid** — cybersecurity enthusiast and Information Systems student at Cyber University, Jakarta.

Everything here is written from coursework, CTF competitions, and authorized lab work. Targets are anonymized, no personal data, credentials, or screenshots with identities are published, and findings are shared for defense: how the bug class works, why it matters, and how to fix it.

## Writeups

| # | Title | Bug class | Severity |
|---|-------|-----------|----------|
| 1 | [SQL Injection Authentication Bypass — Case Study](writeups/01-sql-injection-authentication-bypass.md) | CWE-89 | CVSS 9.8 Critical |
| 2 | [Brute Force Weakness on Login Endpoints](writeups/02-brute-force-weakness.md) | CWE-307 · OWASP A07:2021 | High |
| 3 | [CTF Reflection — Waskita Manunggal Siber 2026](writeups/03-ctf-waskita-manunggal-siber-2026.md) | Competition notes | — |

## Checklists & Principles

- [OWASP Top 10 Web Security Checklist](checklists/owasp-top-10-checklist.md) — the manual testing checklist I run with Burp Suite and Kali Linux.
- [Responsible Disclosure Principles](checklists/responsible-disclosure.md) — how I report findings so they get fixed, not exploited.

## How I Work

1. **Recon** — map the attack surface before touching anything.
2. **Mapping** — understand authentication flows, roles, and business logic.
3. **Testing** — manual, hypothesis-driven checks against OWASP Top 10 classes, Burp Suite first, automation second.
4. **Validation** — confirm real, reproducible impact; no false positives in reports.
5. **Report** — finding, impact, evidence, and a fix developers can apply directly.

## Ethics

Testing only happens on systems I own, coursework targets, CTF environments, or with explicit authorization. Findings are disclosed responsibly to the owner first. No data is kept, shared, or published.

## Contact

- GitHub: [github.com/fakhrasy](https://github.com/fakhrasy)
- LinkedIn: [linkedin.com/in/fakhri-rasyid-015b1929b](https://www.linkedin.com/in/fakhri-rasyid-015b1929b/)
- Live project: [ZETA Super-App](https://zetaapp.my.id) · [source](https://github.com/fakhrasy/zeta-super-app)
