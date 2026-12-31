# S1 — Failed authentication and investigation workflow

**Case ID:** SOC-INC-001 | Windows Failed Authentication  
**Asset:** SOC-Windows-Endpoint, Agent 001  
**Severity / priority:** Low / Low  
**Status:** Completed  
**Verdict:** Benign true positive

## Objective and hypothesis

Confirm that Windows failed authentication events are collected and produce a finding. Practice a complete case-handling workflow instead of treating every failed logon as an intrusion.

## Evidence reviewed

| Field | Observed value |
|---|---|
| Windows Event ID | 4625 |
| event.action / event.outcome | authentication-failure / failure |
| Error code | 0xc000006a (incorrect password) |
| Source IP | 127.0.0.1 (local) |
| Logon type | 2 (interactive) |
| ATT&CK tags in rule | T1110, T1078 |

The search returned low-severity findings. The context was a deliberately incorrect password on the authorized monitored workstation. Neither the event count nor the rule tags establish a brute-force attack.

## Hunt query

```text
wazuh.agent.name: "SOC-Windows-Endpoint" AND event.code: "4625"
```

## Actual analyst workflow

1. Opened the finding and created SOC-INC-001 with a low severity, low priority and TLP:CLEAR.
2. Changed the status from Active to Acknowledged.
3. Reviewed the source, event type and error code.
4. Added an investigation comment describing the authorized test and verdict.
5. Marked the case Completed after recording the decision.

[Saved analyst comment](../screenshots/01-case-acknowledged.png) · [Completed case](../screenshots/02-case-completed.png)

## Decision and proposed escalation

No containment or remediation was required for this finding. No unauthorized access was established. Reassess if new evidence indicates an unexpected source, repeated unexpected failures, or a correlated suspicious successful logon. Escalation and further checks are proposed actions, not additional actions performed in this exercise.

**Lesson:** Document the evidence, reasoning and response decision; closure should be supported by context.
