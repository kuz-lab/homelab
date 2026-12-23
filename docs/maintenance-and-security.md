# Monitoring and Updates

[Overview](../README.md) · [Services](services.md) · [Backups](backups-and-recovery.md)

## Monitoring

| Tool | Question it answers |
| --- | --- |
| **Gatus** on the Raspberry Pi | Is the service reachable? It runs outside the Cubi, so it can report that the Cubi is down. |
| **Healthchecks.io** | Is the home internet connection up? It alerts from outside when the Raspberry Pi stops checking in. |
| **Beszel** | How are CPU, memory, temperature and disks? |
| **[Grafana and InfluxDB](../Metrics/Metrics.md)** | How did power use and load change over time? |
| **Wazuh** | What happened on the machines: sign-ins, file changes, known vulnerabilities? |

**Phone alerts** are kept for problems that need a reaction: a service is down, a backup is missing, a sign-in came from outside, or an account or key file changed. Successful jobs stay silent, and everything else waits on the private website or in a daily summary.

## Updates

A custom controller on the Cubi updates most containers and applications, one machine at a time.

```mermaid
flowchart LR
    Check["Recent backup?<br/>Service healthy?"] --> Snap["Temporary snapshot"]
    Snap --> Update["Install the update"]
    Update --> Verify["Check version<br/>and service"]
    Verify -->|"healthy"| Done["Remove snapshot"]
    Verify -->|"not confirmed"| Hold["Keep snapshot,<br/>stop and report"]
```

- **No automatic rollback.** The application may already have written new data, so that decision stays with a person.
- **New versions wait.** A patch waits 48 hours, a new release line at least a week. Security patches do not wait.
- **Release notes are read first.** An AI model looks for breaking changes and reported problems. It has no access to the machines, and only versions it considers safe are installed.
- **Router first.** The two Proxmox hosts update on Sundays. The Cubi follows only when the ZimaBoard is back and DNS and internet work.

OPNsense, UniFi, Home Assistant and Vaultwarden are updated by hand.

## Vulnerabilities

Wazuh compares installed packages with published vulnerabilities. Those known to be exploited come first; the rest are normally closed by the regular updates. A finding counts as fixed when the installed version confirms it, not when it disappears from the scanner.
