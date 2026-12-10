![Wazuh SOC Incident Response Lab — security events flow through analysis, response and recovery](assets/soc-incident-response-banner.svg)

# Wazuh SOC Incident Response Lab

![Wazuh](https://img.shields.io/badge/SIEM-Wazuh-1670A6) ![Linux](https://img.shields.io/badge/Platform-Linux-36566B) ![Incident response](https://img.shields.io/badge/Focus-Incident%20Response-087F8C) ![Academic lab](https://img.shields.io/badge/Context-Academic%20Lab-146257)

[Architecture](#lab-architecture) · [Incident lifecycle](#incident-response-lifecycle) · [Results](#soc-performance-metrics) · [Deliverables](#project-deliverables)

An academic incident response case study following one controlled SSH password-guessing scenario through detection, triage, containment and technical recovery. The three-person team used Wazuh as a SIEM and applied incident management principles inspired by ISO/IEC 27035. The exercise is not an ISO certification or a production SOC deployment.

**Aymen Gharbi's role:** Incident Manager — coordinated the SOC team, classified and prioritized the incident, decided escalation, tracked the incident, coordinated the response and oversaw recovery validation. Detection and technical response were collective work with the SOC Analyst and Incident Responder.

## Project Overview

On 29 November 2026, a controlled test against an Ubuntu Server produced repeated failed SSH authentications followed by a successful login to a test account. Wazuh alerts and server authentication logs supported a true-positive classification for **INC-001**, prioritized **P3 — Moderate**. The team restricted the source, reset the test credential, hardened OpenSSH and verified technical recovery. Formal operational closure was still subject to the incident manager's decision and post-remediation monitoring.

## Objectives

- Prepare incident governance, roles, escalation criteria and a response lifecycle.
- Practice threat detection, alert triage and log analysis using Wazuh.
- Preserve incident evidence and verify integrity with SHA-256.
- Coordinate containment, remediation and recovery validation in an authorized lab.

## Lab Architecture

```mermaid
flowchart LR
    K["Kali Linux<br/>Controlled test source"] -->|SSH test| U["Ubuntu Server<br/>OpenSSH + Wazuh agent"]
    U -->|Security events| W["Wazuh Server<br/>SIEM monitoring"]
    W --> S["SOC team<br/>Triage and coordination"]
    S --> R["Containment, remediation<br/>and recovery validation"]
```

*Three virtual machines form the monitored academic environment; the SOC team coordinates the response.*

![Architecture of the three-machine incident response laboratory](assets/architecture.png)

*Figure: lab architecture from the original project presentation.*

## Technologies and Tools

| Area | Tools and practices |
|---|---|
| SIEM and threat detection | Wazuh Server and agent; correlated SSH alerts |
| Systems | Linux, Ubuntu Server, Kali Linux, OpenSSH |
| Investigation | Authentication logs, event correlation, alert triage |
| Response | UFW, credential reset, OpenSSH system hardening |
| Evidence | Protected evidence copies and SHA-256 integrity checks |
| Governance | ISO/IEC 27035 principles, RACI and incident tracking |

## SOC Team and Responsibilities

| Contributor | Role | Documented responsibilities |
|---|---|---|
| Aymen Gharbi | Incident Manager | Team and response coordination; classification and priority; escalation decisions; tracking; oversight of recovery and closure decisions |
| Safa Marzouk | SOC Analyst | Wazuh monitoring, alert analysis and qualification, evidence collection |
| Oussema Ben Ahmed | Incident Responder | Technical investigation, containment, remediation and recovery verification |

## Incident Management Framework

The team drafted an incident management policy and a response plan with a proposed RACI, classification, escalation, evidence handling and six operational activities. Both governance documents are **drafts awaiting validation**, not approved institutional policies. The proposed authority, reporting channel and tabletop exercise were not confirmed in the documents.

## Incident Response Lifecycle

1. **Preparation:** Defined roles and governance drafts, prepared the monitored server and tested legitimate SSH access.
2. **Detection and triage:** Reviewed Wazuh alerts, correlated authentication events and classified the incident as P3.
3. **Analysis and containment:** Investigated scope, preserved evidence and restricted SSH access with UFW.
4. **Eradication and remediation:** Reset the test credential and hardened OpenSSH, including disabling direct root SSH and reducing authentication attempts per connection.
5. **Recovery:** Verified administrative SSH access, SSH and Wazuh services, telemetry and evidence integrity.
6. **Lessons learned:** Recorded findings and improvements; post-remediation monitoring remained a condition for formal closure.

## Detection and Alert Analysis

Wazuh rule **5763** reported repeated SSH failures; rule **40112** correlated failures followed by a successful authentication. SSH and PAM logs corroborated the successful test-account session. The investigation did not demonstrate privilege escalation, persistence or lateral movement within the checks performed; this is not proof that all possible activity was absent.

![Wazuh alert details for SSH brute force and authentication failures followed by a success](assets/wazuh-detection.png)

*Figure: Wazuh alert details for SSH brute-force attempts (rule 5763, left) and failures followed by a successful authentication (rule 40112, right).*

## Evidence Preservation

The team exported two evidence files, restricted access and calculated and checked SHA-256 hashes. The original evidence and raw logs are excluded from this repository.

![Cropped verification output showing both evidence files passed their integrity check](assets/evidence-validation.png)

*Figure: cropped verification output from the incident report; both evidence files returned OK.*

## Containment and Remediation

UFW was enabled with restrictive inbound filtering, allowing the administrative source while blocking the test source on SSH. A simple connection test from the test source timed out. The compromised test credential was reset, and OpenSSH configuration was checked and hardened. Password authentication remained enabled during this intervention.

## Recovery Validation

The team verified legitimate administrative SSH access, active SSH and Wazuh services, communication with the Wazuh manager, retained filtering and evidence integrity. These checks establish **technical recovery**, not final operational closure.

![Service and firewall checks after remediation](assets/recovery-validation.png)

*Figure: SSH and Wazuh service status, Wazuh communication and UFW rules during recovery validation.*

## Incident Timeline

Times are local to Tunisia (UTC+1) on 29 November 2026. The containment test is timestamped to the second in the report; its later summary reports recovery to the nearest minute. The presentation gives whole-second milestones.

| Time | Documented event |
|---|---|
| 17:15:17 | Controlled test started |
| 17:15:57.812 | Wazuh rule 5763 alerted |
| 17:16:12 | Successful SSH authentication observed |
| 17:16:13.791 | Wazuh rule 40112 alerted |
| 17:25 | Ticket taken in charge, according to the presentation |
| 17:40 | P3 qualification and escalation, according to the presentation |
| 17:50 | Containment test timed out |
| 18:00 | Remediation and technical recovery reported |

## SOC Performance Metrics

| Measure | Documented observation |
|---|---|
| Scope | 3 virtual machines, 3 team members, 1 incident |
| Governance | 2 draft documents: policy and response plan |
| Detection | 2 Wazuh correlation alerts; approximately 40.8 seconds from test start to first alert |
| Evidence | 2 evidence files protected and verified using SHA-256 |
| Containment validation | Approximately 34 min 02 s after detection |
| Technical recovery | Approximately 44 min 02 s after detection |
| Priority | P3 — Moderate |

The presentation reports the latter durations to the second, based on the first alert and the stated milestones; the incident report reports the recovery milestone to the nearest minute. The containment test is shown at 17:50:00. These timestamps do not establish finer precision for the overall response. All figures describe **one controlled academic scenario**; they are not production SOC averages, generalized detection rates or service-level guarantees.

## Project Deliverables

The original French-language deliverables document the academic exercise.

| Deliverable | Purpose |
|---|---|
| [Incident Management Policy](docs/01_Incident_Management_Policy_FR.pdf) | Draft principles, scope and responsibilities awaiting approval. |
| [Incident Response Plan](docs/02_Incident_Response_Plan_FR.pdf) | Draft roles, escalation criteria, evidence handling and response activities. |
| [INC-001 Incident Report](docs/03_INC-001_Incident_Report_FR.pdf) | Incident qualification, technical evidence, response and recovery checks. |
| [Project Presentation](presentation/SOC_Incident_Response_Presentation_FR.pdf) | Team organization, incident lifecycle, timeline and lessons learned. |

## Lessons Learned

Weak test credentials can enable an otherwise monitored service to be accessed. Restrict SSH sources, use strong credentials and favor administrative keys, maintain detection rules, record evidence handling and monitor after remediation. The report recommends a formal SSH incident playbook.

## Limitations

This is a single academic case, with limited scope and evidence of checks rather than comprehensive forensic assurance. The governance documents and formal closure were not approved in the supplied material.

## Contributors

Aymen Gharbi, Safa Marzouk and Oussema Ben Ahmed — ENET'Com Sfax, Telecommunications Engineering, Cybersecurity specialization, academic year 2026–2027.

## Ethical and Authorized Use

The scenario was performed in an authorized academic lab. Use these materials for defensive learning and incident management on systems for which you have explicit authorization.
