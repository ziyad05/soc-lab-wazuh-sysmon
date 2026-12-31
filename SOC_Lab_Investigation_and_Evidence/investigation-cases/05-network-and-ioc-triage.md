# S5 — DNS/network correlation and threat intelligence triage

## Objective

Relate a DNS query to an outbound connection and investigate an unexpected high-severity threat-intelligence finding.

## Evidence

A controlled request used example.com, a reserved documentation domain.

| Field | Observation |
|---|---|
| DNS event | Sysmon 22 |
| DNS question | example.com |
| DNS result | 172.66.147.243 and 104.20.23.154 |
| Process | powershell.exe, PID 8204 |
| Network event | Sysmon 3 |
| Correlated HTTPS destination | 172.66.147.243:443 |
| Connection direction | Egress |
| Shared process identity | Same ProcessGuid in DNS and HTTPS events |

A second connection used TCP port 80 and a different address. The shared process and similar timing did not establish causation for that connection.

## Hunt query

```text
event.code: "22" AND dns.question.name: "example.com"
```

[DNS result](../screenshots/07-dns-query.png) · [Network search result](../screenshots/08-network-connections.png)

## Threat intelligence finding

Wazuh produced a high-severity finding titled “Malicious URL or domain detected - example.com”. The indicator matched dns.question.name from a circl-osint feed and reported confidence 75.

[Actual finding](../screenshots/09-threat-intelligence-finding.png)

**Verdict:** Contextual false positive. The observed request was the authorized test, and no additional evidence established phishing, compromise or command and control. Severity and feed confidence alone are not proof of malicious activity.

**Recommended action:** Review the indicator's provenance and context before deciding whether exclusion or blocking is justified. No automatic response was configured or performed in the test.

**Lesson:** Correlate the process, DNS answers, network destinations and contextual intelligence; never equate a feed match with an incident.
