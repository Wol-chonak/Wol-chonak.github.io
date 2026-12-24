---
layout: default
title: Junior Cybersecurity Analyst Portfolio (Deutsch)
heading: Junior Cybersecurity Analyst Portfolio
subtitle: Junior Cybersecurity Analyst · SOC Operations (L1) · Schwachstellenmanagement · NIST CSF
lang: de
alt_lang: en
alt_url: /
permalink: /de/
---

> Unterstützung defensiver Security Operations durch strukturiertes Triage, reproduzierbares Vulnerability Scanning und klare Dokumentation.

**Navigation:** [Lebenslauf](./resume/) · [Zertifikate & Weiterbildung](#zertifikate) · [Projekte](#projekte) · [Kenntnisse](#kenntnisse) · [Kontakt](#kontakt)

---

## Zertifikate & Weiterbildung
{: #zertifikate}

| Art | Nachweis / Programm | Details / Zeitraum |
|---|---|---|
| **Zertifikat** | **Google Cybersecurity Professional Certificate** | 9 Kurse · Ausgestellt am **17. Nov. 2026** *(Verifizierungslink wird privat mit Bewerbungen geteilt)* |
| **Weiterbildung** | **MSIT GmbH (Master School Institute of Technology)** — Cyber Analytics Bootcamp (*AI Cybersecurity Analyst*) | 3. Juni 2025 – 9. Februar 2026 · 2.720 Unterrichtsstunden · 56 Wochen *(laut Zertifikat)* · Ausgestellt am 2. Aug. 2026 |

---

## Projekte
{: #projekte}

---

### Projekt 1 — Nuclei × OWASP Juice Shop CI-Demo *(Öffentlich, reproduzierbar)*
{: #projekt-juiceshop}

> **Öffentliches Demo-Repository:** [github.com/Wol-chonak/nuclei-juiceshop-demo](https://github.com/Wol-chonak/nuclei-juiceshop-demo)

Aufbau einer vollständig reproduzierbaren Demo-Pipeline mit eigenen **Nuclei**-YAML-Templates gegen einen isolierten **OWASP-Juice-Shop**-Container in **GitHub Actions**. Ein abhängigkeitsfreies Node.js-Skript parst JSONL-Ausgaben, dedupliziert Findings, erstellt einen Markdown-Bericht sowie Dry-Run-Ticket-Payloads und prüft Severity-basierte CI/CD-Exit-Gates.

- **Umfang:** 6 eigene YAML-Templates (fehlender CSP-Header, permissives CORS, offenes `/ftp`-Listing, Prometheus `/metrics`, Swagger UI `/api-docs/`, `robots.txt`-Recon)
- **Nachweis:** **6 eigene Templates, alle erfolgreich in der CI-Pipeline getestet** gegen `bkimminich/juice-shop` — siehe [`outputs/report.md`](https://github.com/Wol-chonak/nuclei-juiceshop-demo/blob/main/outputs/report.md)
- **Lokale Ausführung:** Enthält eine `docker-compose.yml` zum Start mit einem Befehl

**Stack:** `Nuclei` · `YAML` · `Node.js` · `Docker` · `GitHub Actions` · `OWASP Juice Shop`

---

### Projekt 2 — Automatisierte Staging-Schwachstellen-Pipeline (Nuclei × Linear)
{: #projekt-nuclei}

> **MSIT-Praxispraktikum (Mai – Jul. 2026 · 8 Wochen / 320 Std.) · SaaS-Startup (anonymisiert)**

Aufbau einer reproduzierbaren Schwachstellen-Scan-Pipeline gegen isolierte Staging-Umgebungen. Gefundene Schwachstellen werden strukturiert in Tickets überführt, um Triage und Behebung im CI/CD-Ablauf zu unterstützen.

*Hinweis: Firmenname, interne Kennungen, Infrastrukturdetails und Quellcode bleiben aus Vertraulichkeitsgründen unveröffentlicht. Da die Kunden-Sandbox im Praktikum noch nicht vollständig bereitstand, wird der reproduzierbare Scan-Nachweis im öffentlichen OWASP-Juice-Shop-Demo-Repo oben gezeigt.*

**Umfang & Umsetzung:**

- **3 eigene YAML-Templates** für allgemeine Web- und API-Prüfungen im Staging:
  - Fehlende HTTP-Security-Header (HSTS, CSP, `X-Content-Type-Options`)
  - Permissive CORS-Konfigurationen
  - Exponierte Konfigurationsdateien (z. B. `.env`) sowie Secret-Muster in clientseitigen Antworten
- **TypeScript-Sync-Skript**, das Nuclei-JSON-Ausgaben parst, strukturierte Backlog-Tickets in Linear anlegt, aktive Tickets dedupliziert, Schweregrade auf Prioritäten abbildet und behobene Findings bei sauberen Re-Scans automatisch schließt
- **GitHub-Actions-CI/CD-Workflow** mit Severity-basiertem Exit-Gating (*Critical/High* → Exit `1`, *Medium/Low* → Warnung/Pass, *Info* → Markdown-Recon-Log)
- **Staging-Only-Isolationsrichtlinie:** Aktive Scans laufen ausschließlich gegen autorisierte, isolierte Staging-Ziele — niemals gegen Produktivsysteme.

**Einordnung nach NIST CSF v2.0:**

| Funktion | Umsetzung |
|---|---|
| **Identify** | Erkennt exponierte Konfigurationsdateien und fehlende Header im Staging |
| **Protect** | Prüft Staging-Antworten und Client-Bundles vor dem Release auf Secret-Muster |
| **Detect** | Meldet Regressionen bei geplanten und PR-getriggerten Läufen |
| **Respond** | Erstellt und verfolgt Behebungs-Tickets automatisch nach jedem Scan |

**Stack:** `Nuclei` · `YAML` · `TypeScript` · `Node.js` · `GitHub Actions` · `Linear API` · `NIST CSF v2.0`

---

### Nuclei vs. OWASP ZAP — Ergänzende Abdeckung
{: #nuclei-vs-zap}

Dokumentation, warum die Kombination aus Template-Scanner und DAST-Proxy unterschiedliche Risikoklassen im Staging abdeckt:

| Aspekt | OWASP ZAP (DAST-Proxy) | Nuclei (Template-Scanner) |
|---|---|---|
| **Methode** | Crawlt und fuzzt aktive Web-Sessions | Gezielte deklarative YAML-Prüfungen |
| **Stärke** | Auth-Flows, CSRF, XSS-Injection | Konfigurations-Audits, Header-Checks, CI/CD |
| **Ausgabe** | HTML/XML zur manuellen Prüfung | Strukturiertes JSONL/JSON für Ticket-Sync |

---

### Projekt 3 — OWASP Top 10 for LLM Applications — Audit-Prompt
{: #projekt-owasp}

> **Eigenständiges Forschungsprojekt**

Strukturierter, agentenfähiger Sicherheits-Prüf-Prompt auf Basis der **OWASP Top 10 for LLM Applications (Ausgabe 2025)**:

- **LLM01: Prompt Injection** — Direkte Overrides/Jailbreaks, indirekte Injection über RAG-/Tool-Ausgaben sowie Verschleierung (Base64, Homoglyphen, Mehrsprachigkeit)
- **LLM02–LLM10** — Offenlegung sensibler Daten, Supply Chain, Daten-/Modell-Poisoning, unsichere Ausgabeverarbeitung, Excessive Agency, System-Prompt-Leakage, Vektor-/Embedding-Schwächen, Fehlinformationen, Unbounded Consumption
- Definiert ein strukturiertes Markdown-Berichtsschema (Status, Schweregrad, Nachweis, Maßnahmen, Risikomatrix, Roadmap) samt Python-Starter-Skeleton für automatisierte Tests

**Stack:** `Python` · `OWASP Top 10 for LLM Applications (2025)` · `NIST AI RMF` · `MITRE ATLAS`

---

## Technische Kenntnisse
{: #kenntnisse}

| Bereich | Kenntnisse |
|---|---|
| **SOC & Defensive Security** | SOC Operations (L1), Threat Analysis, Schwachstellenmanagement, Netzwerk-Härtung, Incident-Response-Grundlagen, IAM/MFA, PKI & Verschlüsselung |
| **SIEM** | Splunk, ELK |
| **Security Tools** | Wireshark, Nmap, Metasploit, Nuclei, OWASP ZAP, IDS-Grundlagen |
| **Betriebssysteme** | Linux/Bash, Windows Server |
| **Programmierung & Scripting** | Python (Automatisierung/Scripting), SQL, PowerShell (Grundlagen Administration), TypeScript, Node.js, YAML |
| **CI/CD & Cloud-Sicherheit** | GitHub Actions, Docker, Severity-basiertes Gating, Virtualisierungs- & Cloud-Grundlagen (IaaS/SaaS/VMs/Container), REST-APIs |
| **Frameworks & Standards** | NIST CSF v2.0 (ID, PR, DE, RS), ISO 27001 (Grundlagen), DSGVO-Grundlagen, OWASP Top 10 (Web & LLM) |
| **KI-Sicherheit** | KI-gestützte SOC-/SOAR-/SIEM-Workflows, Adversarial- & Generative-AI-Konzepte, LLM Red Teaming |

---

## Kontakt
{: #kontakt}

- Vollständiges Profil: [Lebenslauf (anonymisiert)](./resume/)
- GitHub: [github.com/Wol-chonak](https://github.com/Wol-chonak)
- Live CI-Demo: [nuclei-juiceshop-demo](https://github.com/Wol-chonak/nuclei-juiceshop-demo)

*Direkte Kontaktdaten sowie namentliche Zertifikats-Verifizierungslinks werden aus OPSEC-Gründen nicht in diesem öffentlichen Repository hinterlegt, sondern privat mit Bewerbungsunterlagen geteilt.*

---

*„Klare Dokumentation macht aus einzelnen Findings belastbare Sicherheitsentscheidungen.“*
