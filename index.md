# Cybersecurity Analyst Portfolio

**Cybersecurity Analyst · SOC Operations (L1) · Vulnerability Management · NIST CSF**

> Supporting defensive security operations through structured triage, repeatable vulnerability scanning, and clear documentation.

**Navigation:** [Resume](./resume/) · [Certifications & Training](#certifications) · [Projects](#projects) · [Skills](#skills) · [Contact](#contact)

---

<a id="certifications"></a>

## Certifications & Training

| Type | Credential / Program | Details / Date |
|---|---|---|
| **Certification** | **Google Cybersecurity Professional Certificate** | 9 courses · Issued **Nov 17, 2026** *(verification link provided privately with applications)* |
| **Bootcamp** | **MSIT — Cyber Analytics Bootcamp** (*AI Cybersecurity Analyst*) | 2,720 hours · 56 weeks · Jun 3, 2025 – Feb 9, 2026 · Issued Aug 2, 2026 |

---

<a id="projects"></a>

## Projects

---

<a id="project-juiceshop"></a>

### Project 1 — Nuclei × OWASP Juice Shop CI Demo *(Public, Reproducible)*

> **Public Lab Repository:** [github.com/Wol-chonak/nuclei-juiceshop-demo](https://github.com/Wol-chonak/nuclei-juiceshop-demo)

Built a fully reproducible, self-contained demo pipeline running custom **Nuclei** YAML templates against an isolated **OWASP Juice Shop** container in **GitHub Actions**. A zero-dependency Node.js script parses JSONL results, deduplicates findings, generates a Markdown report and dry-run ticket payloads, and evaluates severity-based CI/CD exit gates.

- **Scope:** 6 custom YAML templates (missing CSP, permissive CORS, exposed `/ftp` listing, exposed `/metrics`, Swagger UI `/api-docs/`, `robots.txt` recon)
- **Verification:** CI runs real scans against `bkimminich/juice-shop` — [Run #51321979089](https://github.com/Wol-chonak/nuclei-juiceshop-demo/actions/runs/51321979089) (`2026-12-23`, 21s, `success`): **6/6 templates matched** (`3 Medium`, `2 Low`, `1 Info`; 5 dry-run ticket payloads, [report.md](https://github.com/Wol-chonak/nuclei-juiceshop-demo/blob/main/outputs/report.md))
- **Local run:** Includes `docker-compose.yml` for one-command reproduction

**Stack:** `Nuclei` · `YAML` · `Node.js` · `Docker` · `GitHub Actions` · `OWASP Juice Shop`

---

<a id="project-nuclei"></a>

### Project 2 — Automated Staging Vulnerability Pipeline (Nuclei × Linear)

> **Internship Project · SaaS Startup (anonymized)** · 8-week / 320-hour internship · NIST CSF v2.0 Aligned

Built a repeatable vulnerability scanning pipeline targeting isolated staging environments. Findings are parsed into structured tickets to streamline triage and track remediation through CI/CD.

*Note: Client name, internal identifiers, infrastructure details, and source code are intentionally withheld for confidentiality. Because the client sandbox was not finalized during the internship, reproducible scan evidence is demonstrated in the public OWASP Juice Shop demo above.*

**Scope & Implementation:**

- **3 custom YAML templates** for generic web and API staging checks:
  - Missing HTTP security headers (HSTS, CSP, `X-Content-Type-Options`)
  - Permissive CORS configurations
  - Exposed configuration files (e.g., `.env`) and secret patterns in client-facing responses
- **TypeScript sync script** that parses Nuclei JSON output, creates structured backlog tickets in Linear, deduplicates active issues, maps severity to priority, and auto-closes resolved findings on clean re-scans
- **GitHub Actions CI/CD workflow** with severity-based exit gating (*Critical/High* → exit `1`, *Medium/Low* → warning/pass, *Info* → markdown recon log)
- **Staging isolation policy:** Active scans run exclusively against authorized, isolated staging targets — never production.

**NIST CSF v2.0 Alignment:**

| Function | Implementation |
|---|---|
| **Identify** | Discovers exposed configuration files and missing headers in staging |
| **Protect** | Scans staging responses and client bundles for secret patterns prior to release |
| **Detect** | Flags regressions on scheduled and PR-triggered runs |
| **Respond** | Automatically creates and tracks remediation tickets after each scan |

**Stack:** `Nuclei` · `YAML` · `TypeScript` · `Node.js` · `GitHub Actions` · `Linear API` · `NIST CSF v2.0`

---

<a id="nuclei-vs-zap"></a>

### Nuclei vs. OWASP ZAP — Complementary Coverage

Documented why combining a template scanner and a DAST proxy covers distinct risk classes in staging:

| Aspect | OWASP ZAP (DAST Proxy) | Nuclei (Template Scanner) |
|---|---|---|
| **Method** | Crawls and fuzzes live sessions | Targeted declarative YAML checks |
| **Best for** | Auth flows, CSRF, XSS injection | Config audits, header checks, CI/CD |
| **Output** | HTML/XML for manual review | Structured JSONL/JSON for automated ticket sync |

---

<a id="project-owasp"></a>

### Project 3 — OWASP AI Top 10 — LLM Security Audit Prompt

> **Independent Research Project**

Structured an agent-ready security assessment prompt aligned with the **OWASP Top 10 for LLM Applications (2025 edition)**:

- **LLM01: Prompt Injection** — Direct overrides/jailbreaks, indirect injection via RAG/tool output, obfuscation (Base64, homoglyphs, multilingual)
- **LLM02–LLM10** — Sensitive information disclosure, supply chain, data/model poisoning, improper output handling, excessive agency, system prompt leakage, vector/embedding weaknesses, misinformation, unbounded consumption
- Enforces a structured Markdown report schema (status, severity, evidence, remediation, risk matrix, roadmap) and includes a Python starter skeleton for automated probe testing

**Stack:** `Python` · `OWASP LLM Top 10 (2025)` · `NIST AI RMF` · `MITRE ATLAS`

---

<a id="skills"></a>

## Core Competencies

| Category | Skills |
|---|---|
| **SOC & Defensive Security** | SOC Operations (L1), Threat Analysis, Vulnerability Management, Network Hardening, Incident Response Principles, IAM/MFA, PKI & Encryption |
| **SIEM** | Splunk, ELK |
| **Security Tools** | Wireshark, Nmap, Metasploit, Nuclei, OWASP ZAP, IDS Fundamentals |
| **Operating Systems** | Linux/Bash, Windows Server |
| **Programming & Scripting** | Python (Automation/Scripting), SQL, PowerShell (Basic Administration), TypeScript, Node.js, YAML |
| **CI/CD & Cloud Security** | GitHub Actions, Docker, severity-based gating, virtualization & cloud fundamentals (IaaS/SaaS/VMs/containers), REST APIs |
| **Frameworks & Standards** | NIST CSF v2.0 (ID, PR, DE, RS), ISO 27001 (Basic Principles), GDPR/HIPAA basics, OWASP Top 10 (Web & LLM) |
| **AI Security** | AI-augmented SOC/SOAR/SIEM workflows, Adversarial & Generative AI concepts, LLM red teaming |

---

<a id="contact"></a>

## Contact

- Full background: [Resume](./resume/)
- GitHub: [github.com/Wol-chonak](https://github.com/Wol-chonak)
- Live CI Demo: [nuclei-juiceshop-demo](https://github.com/Wol-chonak/nuclei-juiceshop-demo)

*Direct contact details and name-bearing certificate verification links are intentionally omitted from this public repository and shared privately with applications.*

---

*"Clear documentation turns raw findings into actionable security decisions."*
