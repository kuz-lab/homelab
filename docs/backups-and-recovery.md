# Backups and Recovery

All VMs and containers in daily use are backed up in full to Proxmox Backup Server (PBS) and copied to Backblaze B2. The local copy allows a quick restore; the cloud copy covers the loss of the main host or the house.

[Overview](../README.md) · [Services](services.md) · [Monitoring and updates](maintenance-and-security.md)

```mermaid
flowchart LR
    Cubi["Cubi<br/>VMs and containers"] -->|"encrypted"| PBS["Proxmox Backup Server"]
    Zima["ZimaBoard<br/>OPNsense and UniFi"] -->|"encrypted"| PBS
    PBS -->|"verified backups only"| B2["Backblaze B2"]
    Pi["Raspberry Pi and<br/>PBS itself"] -->|"file archives"| B2
```

## How it works

- **Whole services.** Application, database and settings live in one container, so one restore brings everything back.
- **Encrypted at the source.** The Proxmox hosts encrypt the data. The backup server and the cloud provider cannot read it.
- **Deduplicated.** Only changed blocks are stored. An estimate over the earlier full archives showed 222 GB instead of 606 GB for the same history.
- **No circular dependency.** PBS itself and the Raspberry Pi are saved as ordinary archives, so restoring them does not require PBS.
- **Alerts for silence.** A separate check reports backup jobs on the Cubi and cloud copies that failed or never ran.

## Restore tests

| Test | Result |
| --- | --- |
| Container from the local backup | Started, services running, compared files identical |
| UniFi VM from the local backup | Started, controller running |
| OPNsense in an isolated network | Started, web interface and DNS answered; internet and VPN not tested |
| **Container from the cloud copy alone** | Started, compared files identical |

The last test simulated the loss of the main host. A clean backup server was installed on the ZimaBoard and connected to the cloud bucket. With the separately saved encryption key, it restored a container from the Cubi. That server is kept as a standby, normally switched off.

Not yet tested: a restored photo library, checked in Immich, and the current shutdown and recovery sequence after a power failure.
