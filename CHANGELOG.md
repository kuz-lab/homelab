# Milestones

The larger steps in the development of the lab.

[Back to the overview](README.md)

| 2026 | Milestone |
| --- | --- |
| **December** | Main backups moved to [Proxmox Backup Server](docs/backups-and-recovery.md), with a tested restore from the cloud copy |
| | Internal HTTPS and SSH moved to [post-quantum key exchange](docs/network-and-access.md#post-quantum-encryption) |
| | [AI agents](docs/ai-agents.md) work on the infrastructure through a gateway with limited access |
| | Availability checks moved to the Raspberry Pi |
| **November** | [Automatic updates](docs/maintenance-and-security.md#updates) for hosts, containers and applications |
| **October** | Single sign-on with passkeys through Authentik; Technitium DNS on two machines |
| | First web console for AI agents, later [Workbench](docs/workbench.md) |
| **September** | Raspberry Pi added for second DNS and independent monitoring |
| | Application data moved inside the containers, so one backup covers a whole service |
| **August** | [Remote VR access](docs/virtual-desktop-remote-access.md) case study |
| **July** | Docker stacks deployed from a private Git repository; first Ansible playbooks; SSH access through a jump host |
| **June** | Wazuh deployed; metrics moved to InfluxDB 3 |
| **May** | Network split into VLANs; OPNsense moved to its own host |
