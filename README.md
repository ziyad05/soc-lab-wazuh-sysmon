# Personal SOC Lab — Wazuh & Sysmon

![Wazuh](https://img.shields.io/badge/Wazuh-5.0-blue)
![Windows](https://img.shields.io/badge/Windows-11-0078D4)
![Ubuntu](https://img.shields.io/badge/Ubuntu-Server-E95420)
![MITRE ATT&CK](https://img.shields.io/badge/MITRE-ATT%26CK-red)
![Status](https://img.shields.io/badge/Project-Completed-success)

## Project Overview

Design and implementation of a personal Security Operations Center (SOC) lab to develop practical skills in security monitoring, threat detection, incident investigation and detection engineering.

This independent project reproduces selected SOC analyst responsibilities through controlled security simulations and analysis of real endpoint telemetry.

**Author:** Ziyad Ezzaki  
**Institution:** Mohammed V University — Faculty of Sciences, Rabat  
**Academic year:** 2026–2027

## Objectives

- Deploy and configure a SIEM environment.
- Collect and analyze Windows security telemetry.
- Investigate potentially suspicious endpoint activity.
- Develop and validate custom detection rules.
- Practice incident triage and case management.
- Map observed behavior to the MITRE ATT&CK framework.

## Lab Architecture

```mermaid
flowchart TD
    A[Windows 11 Endpoint] --> B[Sysmon]
    A --> C[Windows Security Logs]
    A --> D[File Integrity Monitoring]
    B --> E[Wazuh Agent]
    C --> E
    D --> E
    E --> F[Wazuh Manager - Ubuntu Server]
    F --> G[Wazuh Indexer]
    G --> H[Wazuh Dashboard]
    H --> I[Threat Hunting]
    H --> J[Security Findings]
    H --> K[Incident Investigation]
```

The Wazuh server was deployed in an Ubuntu Server virtual machine using Oracle VirtualBox, with a Windows 11 endpoint connected to the monitoring environment.

## Technologies

| Technology | Purpose |
|---|---|
| Wazuh | SIEM, endpoint monitoring and security findings |
| Sysmon | Detailed Windows system telemetry |
| Ubuntu Server | Security monitoring infrastructure |
| VirtualBox | Virtualization and network configuration |
| PowerShell | Controlled security simulations |
| Sigma | Custom detection engineering |
| MITRE ATT&CK | Threat behavior classification |

## Security Investigations

| Scenario | Telemetry | Result |
|---|---|---|
| Failed authentication | Windows Event ID 4625 | Finding confirmed |
| Encoded PowerShell execution | Sysmon Event ID 1 | Custom finding confirmed |
| Registry Run key modification | Sysmon Event IDs 12 and 13 | Modification and removal observed |
| File integrity monitoring | Wazuh FIM | File creation, modification and deletion observed |
| DNS and network analysis | Sysmon Event IDs 3 and 22 | Network activity correlated |
| Threat intelligence investigation | Wazuh IOC enrichment | Contextual false positive identified |

## Detection Engineering

A custom Sigma detection rule was developed to identify encoded PowerShell execution.

Validation included:

- Offline rule testing using real event data.
- Deployment of the custom detection rule.
- Positive control producing a medium-severity finding.
- Negative control confirming ordinary PowerShell activity was collected without triggering the targeted rule.

The results demonstrate functional detection under the tested conditions, rather than comprehensive detection coverage.

## Incident Investigation

The project also covers an incident-handling workflow:

1. Alert identification.
2. Evidence collection.
3. Contextual analysis.
4. Severity assessment.
5. Case documentation.
6. Recommended response and case closure.

## Skills Acquired

- SIEM deployment and administration
- Windows event log analysis
- Threat hunting and alert triage
- Detection rule development
- Network telemetry correlation
- File integrity monitoring
- False-positive analysis
- Incident reporting
- Technical documentation

## Documentation

The project is documented in English and French, including architecture diagrams, experimental evidence, technical configurations, investigation procedures and limitations.

## Scope and Ethics

All security simulations were conducted on an authorized personal laboratory environment using harmless test actions. This project is intended for defensive cybersecurity education and professional portfolio development.

It is an independent academic-year portfolio project, not a university-supervised assessment.
