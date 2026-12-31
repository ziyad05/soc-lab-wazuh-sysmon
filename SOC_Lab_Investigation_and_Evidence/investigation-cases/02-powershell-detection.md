# S2 — Encoded PowerShell and detection engineering

## Objective

Verify process telemetry, identify a detection gap and validate an experimental custom rule with a harmless positive test and ordinary negative control.

## Evidence and outcome

| Test | Collected event | Targeted finding |
|---|---|---|
| Initial encoded command | Sysmon 1 | None located in the initial search |
| Offline test with real Sysmon XML | 47 normalized fields | 1 rule matched |
| Repeated encoded command | Sysmon 1 | Medium-severity custom finding |
| Ordinary PowerShell command | Sysmon 1 | None located in the targeted 15-minute search |

The positive command only displayed “SOC Lab Simulation.” The negative control displayed “SOC-Lab-Negative-Control” using the ordinary unencoded command parameter.

**Rule:** SOC Lab - Encoded PowerShell Execution  
**ATT&CK:** T1059.001 (PowerShell)  
**Status:** Experimental

## Hunt queries

```text
event.dataset: "sysmon" AND event.code: "1" AND process.command_line: *EncodedCommand*
```

```text
event.dataset: "sysmon" AND event.code: "1" AND process.command_line: *SOC-Lab-Negative-Control*
```

```text
wazuh.rule.title: "SOC Lab - Encoded PowerShell Execution" AND process.command_line: *SOC-Lab-Negative-Control*
```

## Evidence

- [Initial finding search](../screenshots/03-initial-powershell-findings-search.png)
- [Live positive finding](../screenshots/10-custom-rule-positive.png)
- [Negative-control event](../screenshots/11-negative-control-event.png)
- [Negative-control command line](../screenshots/12-negative-control-command-line.png)
- [No targeted finding for the negative control](../screenshots/13-negative-control-findings.png)

See the [rule and validation notes](../detection-rules/README.md).

## Interpretation and limits

The custom rule successfully identified the tested encoded process. The ordinary event was still collected, with no matching finding in the searched interval. Both executions were benign. The controls were performed at different times; no concurrent positive control independently verified detector availability at the negative-control time. The tests cannot establish representative accuracy, coverage or false-positive rates.

**Lesson:** Validate collection separately from rule matching and always consider legitimate administrative uses.
