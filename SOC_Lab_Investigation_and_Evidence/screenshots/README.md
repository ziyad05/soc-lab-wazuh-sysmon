# Selected experimental evidence

These are existing cropped or redacted captures from the technical reports, not reconstructed interfaces. They are intentionally limited to screenshots useful for evaluating the experiments. Field-level details and interpretation appear in the [investigation records](../investigation-cases/README.md) and the full reports.

| Screenshot | Evidence |
|---|---|
| [01-case-acknowledged.png](01-case-acknowledged.png) | Actual Wazuh case with acknowledged status and saved investigation comment. |
| [02-case-completed.png](02-case-completed.png) | Actual Wazuh case with completed status. |
| [03-initial-powershell-findings-search.png](03-initial-powershell-findings-search.png) | Initial targeted search with no matching finding; query is truncated by the UI. |
| [04-registry-set-event.png](04-registry-set-event.png) | Discover result for Sysmon Event 13; normalized field details are documented in scenario S3. |
| [05-registry-delete-event.png](05-registry-delete-event.png) | Discover result for Sysmon Event 12; normalized field details are documented in scenario S3. |
| [06-file-integrity-findings.png](06-file-integrity-findings.png) | Three findings for file creation, modification and deletion. |
| [07-dns-query.png](07-dns-query.png) | Discover search result for the example.com DNS query. |
| [08-network-connections.png](08-network-connections.png) | Two network events returned by the shared process identity search. |
| [09-threat-intelligence-finding.png](09-threat-intelligence-finding.png) | High-severity IOC finding for the example domain, assessed as a contextual false positive. |
| [10-custom-rule-positive.png](10-custom-rule-positive.png) | One medium-severity finding after the encoded PowerShell test. |
| [11-negative-control-event.png](11-negative-control-event.png) | Discover returned one event for the ordinary PowerShell command marker. |
| [12-negative-control-command-line.png](12-negative-control-command-line.png) | Expanded process command line shows the non-encoded control. |
| [13-negative-control-findings.png](13-negative-control-findings.png) | No results for the custom rule title and negative-control marker in the searched window. |

The screenshots preserve the displayed event dates and times. They do not establish project duration or detector execution latency. The later negative-control dashboard time zone was not independently revalidated. Other screenshots containing unnecessary local identifiers are not included in this selection.
