# Encoded PowerShell execution detection

## Detection hypothesis

Detect a Sysmon process creation event in which `powershell.exe` is executed with the full `-EncodedCommand` argument. Encoded commands can be used legitimately; a match is an investigation signal rather than proof of malicious behavior.

| Item | Setting |
|---|---|
| Integration | soc-lab-windows |
| Detector | soc-lab-powershell-detector |
| Event source | wazuh-events-v5-system-activity |
| Schedule | 1 minute |
| Severity / status | Medium / experimental |
| ATT&CK | T1059.001 — PowerShell |

## Recorded validation

| Test | Expected | Observed |
|---|---|---|
| Offline Log test with real Sysmon XML | One matching rule | One rule matched |
| Positive control: harmless encoded output command | Event and medium finding | Finding confirmed |
| Negative control: ordinary unencoded PowerShell output command | Event, no targeted finding | Event collected; no matching finding in the searched interval |

The live finding was identified by the title **SOC Lab - Encoded PowerShell Execution**. The negative control was verified in Discover and Threat Hunting / Findings. These tests do not estimate the false-positive or false-negative rate over a representative dataset.

## Provenance and limitations

The YAML file transcribes the draft visible in the Wazuh editor. The live rule received a separate identifier, and the final exported YAML was not retained. Recreate or verify the selection in the appropriate Wazuh integration before reuse; the draft file is not a tested drop-in import for Wazuh or other Sigma engines. See Chapter 5 and Appendix B of the technical report.
