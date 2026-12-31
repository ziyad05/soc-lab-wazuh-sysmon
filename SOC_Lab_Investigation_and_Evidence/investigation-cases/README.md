# SOC investigation records

These records summarize controlled tests conducted on an authorized personal lab using Wazuh 5.0 and Sysmon. They are concise portfolio notes based on the full technical reports, submitted event data and screenshots, not newly generated incidents or exports.

| Scenario | Record | Outcome |
|---|---|---|
| S1 | [Failed authentication and case handling](01-authentication-case.md) | Benign true positive; actual Wazuh case completed |
| S2 | [Encoded PowerShell](02-powershell-detection.md) | Initial detection gap; custom-rule positive and negative controls |
| S3 | [Registry modification](03-registry-monitoring.md) | Event collection corrected; cleanup verified |
| S4 | [File integrity monitoring](04-file-integrity.md) | Three file-change findings |
| S5 | [Network and threat intelligence](05-network-and-ioc-triage.md) | DNS/network correlation; contextual false positive |

Only SOC-INC-001 was opened and closed as a Wazuh case in the evidence retained. The remaining entries are investigation summaries, not claims of separate case-management records. All tests were authorized. See [the screenshot index](../screenshots/README.md) for supporting evidence.

The following distinctions apply throughout:
- A collected event proves visibility into the observed behavior, not necessarily detection by a rule.
- A finding signals a rule match and does not by itself establish compromise.
- Proposed escalation and response actions are clearly separated from actions actually performed.
