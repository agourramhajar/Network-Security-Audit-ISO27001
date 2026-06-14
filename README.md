# Network Security Audit - ISO 27001 Compliance

> Network security audit conducted during a one-month internship at an IT services company, assessing the organization's local network infrastructure compliance with the **ISO/IEC 27001** international standard.

> Note: All technical details, audit findings, and results are confidential and are not published in this repository.

---

## Overview

This project documents a real-world network security audit mission carried out in a professional environment. The primary objective was to evaluate the compliance of the company's network infrastructure against the requirements of **ISO/IEC 27001** — the international framework for establishing an Information Security Management System (ISMS).

---

## Audit Scope - ISO 27001 Domains Covered

The audit covered the following ISO 27001 Annex A control domains:

| Domain | Reference |
|---|---|
| Access Control | A.9 |
| Network Security | A.13 |
| Systems & Equipment Management | A.12 |
| Logging & Monitoring | A.12.4 |
| Incident Response | A.16 |
| Business Continuity | A.17 |
| Compliance | A.18 |
| Security Assessment | A.18.2 |

---

## Controls Assessed

**A.9 - Access Control**
- Password-protected session
- User accounts management
- Strong authentication (MFA/2FA)
- User groups and admin rights
- Local privileged accounts
- Trusted Hosts definition for administrator accounts

**A.13 - Network Security**
- Firewall enabled
- VPN installed
- Real network segmentation (VLAN)
- FortiGate firewall configuration
- Clear NAT rules documentation
- Overly permissive firewall rules
- Active network capture

**A.12 - Systems & Equipment Management**
- Antivirus / EDR active
- FortiGate configuration backup
- IDS/IPS or EDR active
- Windows updates
- Software patches (Office, PDF...)
- FortiOS firmware version and last update date
- Vulnerability analysis

**A.12.4 - Logging & Monitoring**
- SIEM agent presence
- System logs collected
- Log analysis procedures
- Centralized security console
- Traffic logging (SIEM, Wireshark)
- NTP synchronization

**A.16 - Incident Response**
- Incident management plan
- Incident log
- Test simulation (phishing, etc.)

**A.17 - Business Continuity**
- Business Recovery Plan (BRP/BCP)

**A.18 - Compliance**
- GDPR compliance
- Compliance with legal obligations (GDPR, CNDP)
- Security tool licenses
- Evidence retention (security logs)

**A.18.2 - Security Assessment**
- External network security audit
- Internal security audit
- Security gap tracking

---

## Methodology

The audit followed the **PDCA (Plan-Do-Check-Act)** continuous improvement cycle:

| Phase | Description |
|---|---|
| PLAN | Scope definition, audit checklist creation based on ISO 27001 Annex A |
| DO | Technical investigation — firewall analysis, access control review, network segmentation assessment |
| CHECK | Gap analysis — identification of non-conformities against ISO 27001 controls |
| ACT | Remediation roadmap and priority recommendations delivery |

**Scoring methodology:**

| Compliance | Score |
|---|---|
| Yes | 1 |
| Partial | 0.5 |
| No | 0 |

| Overall Compliance Rate | Level |
|---|---|
| >= 85% | Very Good |
| 70 - 84% | Good |
| 50 - 69% | Acceptable |
| < 50% | Insufficient |

**Non-conformity classification:**

| Type | Criticality | Weighting |
|---|---|---|
| Major | Critical | 3 |
| Minor | Important | 2 |
| Observation | Less critical | 1 |

---

## Repository Contents

```
Network-Security-Audit-ISO27001/
├── README.md
└── audit/
    ├── ISO27001-Audit-Checklist-Template.xlsx    # Checklist template (French)
    └── ISO27001-Audit-Checklist-Template-EN.xlsx # Checklist template (English)
```

The checklist templates include 4 sheets:
- **Compliance Checklist** — All controls to verify with observation and evidence fields
- **Non-Conformity Types** — Classification of identified gaps by type and criticality
- **Scoring** — Weighted scoring system to calculate the overall compliance level
- **Gap Analysis** — Structured table to document gaps and remediation recommendations

---

## Tools & Technologies

| Category | Tool / Technology |
|---|---|
| Firewall | FortiGate (Fortinet) |
| Log Analysis | FortiAnalyzer |
| Network Mapping | Draw.io |
| Gap Analysis | Custom checklist based on ISO 27001 Annex A |
| Framework | ISO/IEC 27001:2022 |

---

## Context

- **Type:** Introductory internship
- **Duration:** June 17, 2025 - July 16, 2025 (1 month)
- **Program:** Artificial Intelligence & Cybersecurity (IACS), ENSA Beni Mellal
- **Academic year:** 2024-2025

---

## Author

Hajar AGOURRAM - AI & Cybersecurity Student, ENSA Beni Mellal
