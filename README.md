# Wazuh SOC Incident Response Lab

An academic cybersecurity case study demonstrating end-to-end security incident management and technical response using Wazuh SIEM.

## Overview

The project investigates a controlled SSH brute-force incident (INC-001) in a three-VM academic laboratory. It combines SOC monitoring, incident management, evidence preservation, containment, remediation and recovery validation with governance inspired by ISO/IEC 27035.

- **Incident date:** November 29, 2026
- **Environment:** Isolated academic lab
- **Incident classification:** True positive, P3 (Moderate)
- **Technical outcome:** Containment, remediation and recovery verified
- **Formal closure:** Not established in the supplied incident report

## Architecture

```mermaid
flowchart LR
    A["Kali Linux<br/>Controlled test source"] --> B["Ubuntu Server<br/>OpenSSH + Wazuh Agent"]
    B -->|Security events| C["Wazuh Server<br/>SIEM and monitoring"]
    C --> D["SOC Team<br/>Triage and incident coordination"]
    D --> E["Response<br/>Containment, remediation and recovery"]
```

## Technologies and methodology

| Area | Technologies / concepts |
|---|---|
| SIEM and monitoring | Wazuh Server, Wazuh Agent, security alert correlation |
| Operating systems | Ubuntu Server, Kali Linux |
| Investigation | SSH authentication logs, event correlation, incident triage |
| Evidence integrity | SHA-256 |
| Defensive controls | UFW, OpenSSH hardening, credential remediation |
| Governance | ISO/IEC 27035-based incident management, RACI, escalation and prioritization |
| Performance evaluation | Detection, containment and recovery times |

## Incident response lifecycle

1. **Preparation:** Defined an incident management policy, response plan, roles and escalation criteria; prepared the monitored lab.
2. **Detection and triage:** Correlated Wazuh alerts with SSH authentication logs and classified INC-001 as a confirmed true positive.
3. **Analysis and containment:** Assessed impact, documented the investigation, preserved evidence and restricted unauthorized network access.
4. **Eradication:** Remediated the compromised test credential and hardened OpenSSH.
5. **Recovery:** Verified legitimate administrative access, SSH availability, Wazuh communication and evidence integrity.
6. **Lessons learned:** Documented root cause, response outcomes and recommended improvements.

## Results

| Metric | Observed result |
|---|---|
| Lab environment | 3 virtual machines |
| SOC team | 3 members |
| Incident priority | P3 (Moderate) |
| Time to detect | 40.8 seconds |
| Time from detection to containment | 34 min 02 s |
| Time from detection to verified technical recovery | 44 min 02 s |
| Evidence integrity | 2 evidence files verified with SHA-256 |
| Governance deliverables | 2 draft documents: policy and response plan |
| Recovery | Legitimate SSH access and Wazuh monitoring verified |

All timing results refer to a single controlled academic scenario. They are not average SOC performance measurements or production service-level guarantees. No privilege escalation, persistence or lateral movement was demonstrated within the performed checks.

## Team and responsibilities

| Contributor | Role | Responsibilities |
|---|---|---|
| Aymen Gharbi | Incident Manager | Coordination, classification, prioritization, escalation and incident tracking |
| Safa Marzouk | SOC Analyst | Wazuh monitoring, alert analysis, qualification and evidence collection |
| Oussema Ben Ahmed | Incident Responder | Technical investigation, containment, remediation and recovery verification |

## Documentation

The following French-language deliverables are intended for publication as reviewed, sanitized copies:

- [Incident Management Policy](docs/01_Incident_Management_Policy_FR.pdf) — governance, roles and responsibilities.
- [Incident Response Plan](docs/02_Incident_Response_Plan_FR.pdf) — RACI, incident classification, escalation and response lifecycle.
- [INC-001 Incident Report](docs/03_INC-001_Incident_Report_FR.pdf) — investigation, technical response, validation and lessons learned.
- [Project Presentation](presentation/SOC_Incident_Response_Presentation_FR.pdf) — architecture, incident lifecycle and results.

The policy and response plan are academic draft documents, not approved enterprise policies or proof of ISO certification.

## Scope and limitations

This project was conducted in an authorized academic environment for defensive security learning. It is a documented case study, not a production SOC or a general-purpose incident response platform. Technical recovery was verified; final operational closure was subject to the incident manager's validation and post-remediation monitoring.

Raw logs, credentials, private keys, password lists and unredacted sensitive screenshots are not intended for public distribution.

## Academic context

ENET'Com Sfax — Telecommunications Engineering, Cybersecurity specialization — Academic year 2026–2027.
