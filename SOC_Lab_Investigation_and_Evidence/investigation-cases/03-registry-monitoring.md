# S3 — Windows registry monitoring

## Objective

Investigate the visibility of a controlled startup-configuration change and correct the missing RegistryEvent telemetry.

## Investigation

The test used a temporary Run-key value named SOCLabPersistence pointing to notepad.exe. The value existed, but the expected Sysmon Event 13 was initially absent from both local logs and Wazuh. Reviewing the effective Sysmon configuration identified the missing RegistryEvent category. The logging filter was added and the configuration reloaded.

## Observed evidence

| Field | Modification | Cleanup |
|---|---|---|
| Sysmon event code | 13 | 12 |
| event.action | registry-value-modified | DeleteValue |
| process.name | powershell.exe | powershell.exe |
| process.pid | 8204 | 8204 |
| registry.value | SOCLabPersistence | SOCLabPersistence |
| registry.data.strings | notepad.exe | Not present |

[Modification search result](../screenshots/04-registry-set-event.png) · [Deletion search result](../screenshots/05-registry-delete-event.png)

**Outcome:** Both operations were observed after correcting the logging configuration. No matching automatic finding was located in the targeted search. The temporary test value was removed. Actual startup execution was not tested.

**ATT&CK context:** T1547.001 (Registry Run Keys / Startup Folder).

**Lesson:** Check telemetry at the source before assuming a SIEM rule or forwarding problem. Registry modification by itself does not establish compromise.
