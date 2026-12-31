# S4 — File integrity monitoring

## Objective

Confirm that Wazuh's real-time file integrity monitoring captures file creation, modification and deletion within a dedicated test directory.

## Configuration and query

The monitored directory was C:\SOC-Lab\FIM-Test. The existing agent configuration was backed up and extended for real-time monitoring. The initial scan completed and real-time monitoring started.

```text
event.dataset: "wazuh.fim" AND file.name: "confidential.txt"
```

## Observed findings

| Action | Size recorded | Severity |
|---|---:|---|
| Created | 41 bytes | Low |
| Modified | 78 bytes | Medium |
| Deleted | 78 bytes (last known size) | Medium |

The modification event included previous and new size, modification time and cryptographic hashes. SHA-256 changed from:

```text
1823f5ffb8ad06a1ac42f08d09d2d555db1cbcbe101b9b4e41fde7a83fdc9f3c
```

to:

```text
7206feee8f3bd00097fb8173544e1af9b94e32f5b761365d62b56949394a3738
```

[All three FIM findings](../screenshots/06-file-integrity-findings.png)

The deletion rule was tagged T1070.004 and T1485 by Wazuh. The operation was an authorized lab cleanup, not evidence of data destruction by an adversary.

**Outcome:** All three test operations were reported. This confirms the configured file/directory scope, not whole-system coverage or identification of the person who performed a change.

**Lesson:** Establish a baseline and compare file metadata before deciding whether a change is suspicious.
