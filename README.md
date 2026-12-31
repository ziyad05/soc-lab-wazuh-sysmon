# Personal SOC Lab — Wazuh & Sysmon

![Wazuh](https://img.shields.io/badge/Wazuh-5.0-blue)
![Windows](https://img.shields.io/badge/Windows-11-0078D4)
![Ubuntu](https://img.shields.io/badge/Ubuntu-Server-E95420)
![MITRE ATT&CK](https://img.shields.io/badge/MITRE-ATT%26CK-red)
![Status](https://img.shields.io/badge/Project-Completed-success)

## Project Overview

Design and implementation of a personal Security Operations Center (SOC) lab to develop practical skills in security monitoring, threat detection, incident investigation and detection engineering.

This independent project reproduces selected SOC analyst responsibilities through controlled security simulations, centralized log collection and analysis of real endpoint telemetry.

**Author:** Ziyad Ezzaki  
**Institution:** Mohammed V University — Faculty of Sciences, Rabat  
**Academic year:** 2026–2027

## Objectives

- Deploy and configure a SIEM environment.
- Collect and analyze Windows security telemetry.
- Investigate potentially suspicious endpoint activity.
- Develop and validate custom detection rules.
- Practice alert triage, incident reporting and case management.
- Map observed behavior to the MITRE ATT&CK framework.
- Distinguish legitimate activity from actual security threats.

## Lab Architecture

```mermaid
flowchart TD
    A[Windows 11 Endpoint] --> B[Sysmon]
    A --> C[Windows Security Logs]
    B --> E[Wazuh Agent]
    C --> E
    A --> D[File Integrity Monitoring]
    D --> E
    E --> F[Wazuh Manager - Ubuntu Server]
    F --> G[Wazuh Indexer]
    G --> H[Wazuh Dashboard]
    H --> I[Threat Hunting]
    H --> J[Security Findings]
    H --> K[Incident Investigation]
```

The Wazuh server was deployed on an Ubuntu Server virtual machine using Oracle VirtualBox. A Windows 11 endpoint was connected to the monitoring infrastructure through a host-only network.

## Technologies

| Technology | Purpose |
|---|---|
| Wazuh | SIEM, endpoint monitoring and security findings |
| Sysmon | Detailed Windows system telemetry |
| Ubuntu Server | Hosting the security monitoring infrastructure |
| VirtualBox | Virtualization and network configuration |
| PowerShell | Controlled security simulations |
| Sigma | Custom detection engineering |
| MITRE ATT&CK | Threat behavior classification |
| DQL | Security event searching and investigation |

## Security Investigations

| Scenario | Telemetry | Result |
|---|---|---|
| Failed authentication | Windows Event ID 4625 | Finding confirmed |
| Encoded PowerShell execution | Sysmon Event ID 1 | Custom finding confirmed |
| Registry Run key modification | Sysmon Event IDs 12 and 13 | Modification and removal observed |
| File integrity monitoring | Wazuh FIM | Three file-change findings |
| DNS and network analysis | Sysmon Event IDs 3 and 22 | Network activity correlated |
| Threat intelligence investigation | Wazuh IOC enrichment | Contextual false positive identified |

## Detection Engineering

A custom Sigma detection rule was developed to identify PowerShell processes executed with the EncodedCommand parameter.

**Rule name:** SOC Lab - Encoded PowerShell Execution  
**Severity:** Medium  
**Status:** Experimental  
**MITRE ATT&CK:** T1059.001 — PowerShell

### Validation Results

| Test | Result |
|---|---|
| Offline rule validation using real Sysmon XML | One rule matched |
| Positive control — harmless encoded command | Event collected and finding generated |
| Negative control — ordinary PowerShell command | Event collected without a matching targeted finding |

The results demonstrate functional detection under the tested conditions. The controls were performed at different times and do not establish comprehensive detection coverage or representative accuracy.

[Explore the custom detection rule](./detection-rules/)

## Incident Investigation and Case Management

The project includes a complete investigation workflow demonstrated through the Windows failed authentication case, SOC-INC-001.

```mermaid
flowchart LR
    A[Alert Detection] --> B[Triage]
    B --> C[Case Creation]
    C --> D[Acknowledgment]
    D --> E[Investigation]
    E --> F[Classification]
    F --> G[Response Decision]
    G --> H[Case Closure]
```

The investigated authentication failure was classified as a benign true positive because the activity originated from an authorized local test.

The case was created, acknowledged, documented and marked as completed.

[Explore the investigation records](./investigation-cases/)

## Experimental Highlights

### Custom PowerShell Detection

![Custom PowerShell Finding](./screenshots/10-custom-rule-positive.png)

The custom detection rule generated a medium-severity finding for the controlled encoded PowerShell execution.

### Negative Control

![Negative Control](./screenshots/13-negative-control-findings.png)

Ordinary PowerShell activity was collected, but the targeted finding was not found within the investigated time window.

### File Integrity Monitoring

![FIM Findings](./screenshots/06-file-integrity-findings.png)

Wazuh reported the creation, modification and deletion of a monitored test file.

### Incident Investigation and Closure

![Completed Investigation](./screenshots/02-case-completed.png)

The completed authentication case demonstrates a documented investigation and justified response decision.

### Threat Intelligence Analysis

![Threat Intelligence Finding](./screenshots/09-threat-intelligence-finding.png)

A high-severity threat intelligence finding was investigated and classified as a contextual false positive.

## Skills Acquired

### Security Operations

- SIEM deployment and administration
- Security monitoring
- Windows event log analysis
- Threat hunting
- Alert triage and classification
- Incident investigation and reporting

### Detection Engineering

- Sysmon configuration
- Sigma rule development
- Detection hypothesis formulation
- Positive and negative control testing
- MITRE ATT&CK classification
- False-positive analysis

### Technical Infrastructure

- Linux server administration
- Virtualization
- Network configuration
- DNS and network telemetry correlation
- File integrity monitoring
- Technical troubleshooting

## Project Documentation

Complete technical reports are available in both English and French.

| Language | Report |
|---|---|
| English | [Read the English report](./Ziyad_Ezzaki_SOC_Lab_Report_English.pdf) |
| French | [Read the French report](./SOC_Wazuh_Sysmon_FR.pdf) |

The reports include theoretical foundations, deployment procedures, architecture diagrams, experimental results, incident-handling methodology, configuration references and lessons learned.

## Repository Contents

| Section | Description |
|---|---|
| [Configurations](./configurations/) | Sysmon, Wazuh and network configuration references |
| [Detection Rules](./detection-rules/) | Custom Sigma rule and validation notes |
| [Investigation Cases](./investigation-cases/) | Five documented security investigation scenarios |
| [Experimental Evidence](./screenshots/) | Authentic lab screenshots and findings |

## Limitations and Future Improvements

- Expand detection coverage to additional endpoints.
- Introduce Linux endpoint monitoring.
- Develop and validate more custom detection rules.
- Perform broader detection validation using representative test cases.
- Explore automated incident response.
- Integrate network-based intrusion detection.

The provided configuration references and rule draft were reconstructed from documented lab evidence where complete original exports were unavailable.

## Scope and Ethics

All security simulations were conducted in an authorized personal laboratory environment using harmless test actions.

The project is intended exclusively for defensive cybersecurity education, technical skill development and professional portfolio demonstration.

This is an independent portfolio project, not a university-supervised assessment.

## Author

**Ziyad Ezzaki**

Mohammed V University — Faculty of Sciences, Rabat, Morocco.



