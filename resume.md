---
layout: default
title: Resume
permalink: /resume/
---

# Resume — Cybersecurity Analyst

**SOC Operations (L1) · Vulnerability Management · Incident Response**

[← Back to Portfolio](../)

> **Privacy Note:** Personal identifiers (full name, phone number, email, social profiles, exact employers, locations, and name-bearing credential IDs/links) are intentionally redacted on this public page and shared privately with applications.

---

## Profile

Cybersecurity Analyst with completed hands-on training (2,720 hours, specialized in AI Cybersecurity Analyst) in vulnerability assessment, incident response, and system hardening, supported by the **Google Cybersecurity Professional Certificate**. Combines early Tier-1 IT support experience with operational discipline from team leadership in high-pressure environments. Focused, reliable, and ready to support security operations with clear analysis and structured documentation.

---

## Certifications

- **Google Cybersecurity Professional Certificate** — *9 courses · Issued Nov 17, 2026* *(verification link shared privately)*

---

## Security Practice & Projects

### Nuclei × OWASP Juice Shop — Public CI Scan Demo
*Repository:* [github.com/Wol-chonak/nuclei-juiceshop-demo](https://github.com/Wol-chonak/nuclei-juiceshop-demo)
- Created 6 custom Nuclei YAML templates targeting an isolated OWASP Juice Shop container in GitHub Actions (CSP, CORS, `/ftp` directory listing, `/metrics`, Swagger UI, `robots.txt`).
- Built a zero-dependency Node.js parser generating deduplicated Markdown reports, dry-run ticket payloads, and severity-based CI/CD gating.
- Verified live CI scan ([Run #51321979089](https://github.com/Wol-chonak/nuclei-juiceshop-demo/actions/runs/51321979089), `2026-12-23`, 21s): **6/6 templates matched** (`3 Medium`, `2 Low`, `1 Info`; 5 dry-run tickets; `0 Critical/High` so gate exited `0`).

### Automated Staging Vulnerability Pipeline (Nuclei × Linear) — *Internship, SaaS Startup (anonymized)*
- Developed **3 custom Nuclei YAML templates** for HTTP security headers, permissive CORS configurations, and exposed config/secret patterns against authorized staging targets.
- Built a TypeScript sync script to parse JSON results, deduplicate active tickets in Linear, map severity to priority, and auto-close resolved findings on clean re-scans.
- Integrated GitHub Actions severity-based exit gating (hard fail for Critical/High) and documented a staging-only isolation policy aligned with NIST CSF v2.0.
- Details: [Project 2](../#project-nuclei)

### OWASP AI Top 10 — LLM Security Audit Prompt *(Independent Research)*
- Created an agent-ready audit framework covering LLM01–LLM10 (2025 edition) with a structured Markdown report schema and Python starter test skeleton.
- Details: [Project 3](../#project-owasp)

---

## Education & Training

### MSIT (Master School Institute of Technology) — Cyber Analytics Bootcamp
*Jun 3, 2025 – Feb 9, 2026 · 2,720 hours / 56 weeks · Certificate issued Aug 2, 2026 · Specialization: AI Cybersecurity Analyst*

- **Solo Project:** *Secure Network Implementation and Monitoring*
- **Internship:** 8 weeks / 320 hours applied security workflow automation
- **Core domains:** Windows & Linux administration, firewalls/VPNs/segmentation, IAM/MFA, encryption/PKI, system hardening, incident response, SQL/Bash/Python, virtualization & cloud fundamentals, NIST/ISO/GDPR/HIPAA
- **AI Security:** AI-augmented SIEM/SOAR/SOC workflows, adversarial & generative AI testing and defense

---

## Technical Skills

| Category | Skills |
|---|---|
| **SOC & Defensive Security** | SOC Operations (L1), Threat Analysis, Vulnerability Management, Network Hardening, Incident Response Principles, IAM/MFA, PKI & Encryption |
| **SIEM** | Splunk, ELK |
| **Security Tools** | Wireshark, Nmap, Metasploit, Nuclei, OWASP ZAP, IDS Fundamentals |
| **Operating Systems** | Linux/Bash, Windows Server |
| **Programming & Scripting** | Python (Automation/Scripting), SQL, PowerShell (Basic Administration), TypeScript, Node.js, YAML |
| **Frameworks & Standards** | NIST CSF v2.0, ISO 27001 (Basic Principles), GDPR/HIPAA basics, OWASP Top 10 (Web & LLM) |

---

## IT Support Experience *(Anonymized)*

### IT Support (Tier 1) — *External Business Partners*
*Feb 2018 – Jan 2019*

- Resolved 20–30 technical support tickets per week covering software, connectivity, and user-access issues.
- Documented incidents and resolutions clearly to improve traceability and prevent recurring issues.

---

## Additional Experience *(Anonymized, Condensed)*

### Operations & Team Leadership — *Hospitality & Large-Scale Events*
*Feb 2019 – Present*

- Supervised teams of 10–15 staff across high-volume venues and major events; trained 10+ new hires on standard procedures.
- Maintained zero-discrepancy cash reconciliation and independent inventory control under peak-hour pressure.
- Reduced event setup delays by an estimated 10–15% through structured delegation and real-time issue resolution.

### Volunteering — *Community Assistance*
*Aug 2024 – Present*

- Active volunteer supporting individuals in high-need situations with calm, empathetic communication.

---

## Soft Skills

- Calmness under Pressure
- Effective Communication & Training
- Meticulous Organization and Detail
- Conflict Resolution & Mentorship

---

## Languages

- **German** — Native
- **English** — Full professional proficiency
- **Russian** — Limited working proficiency

---

[← Back to Portfolio](../) · [GitHub Profile](https://github.com/Wol-chonak)
