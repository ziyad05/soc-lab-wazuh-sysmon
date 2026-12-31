# Lab configuration references

These files were reconstructed from the configuration excerpts and console output captured during the lab. They are not exported backups of the complete deployed configuration.

| File | Purpose |
|---|---|
| `sysmon-config.xml` | Windows process, connection, DNS, file creation and registry telemetry. |
| `wazuh-agent-fragments.xml` | Sysmon event collection and real-time file integrity monitoring. |
| `netplan-example.yaml` | Example Ubuntu network settings for NAT and a host-only lab network. |

## Usage notes

- Check compatibility with your Sysmon version and preserve any existing configuration before applying changes. The Sysmon schema observed in the lab was 4.90.
- Merge the Wazuh fragments into the existing agent configuration. Do not overwrite the complete `ossec.conf`; preserve the default monitored paths, agent connection settings and existing log channels.
- Verify network interface names before adapting Netplan. The IP is a private address from the isolated lab network.
- No passwords, enrollment tokens, private keys or host credentials are included.
- See Appendix B of the technical report for provenance, scope and validation checkpoints.
