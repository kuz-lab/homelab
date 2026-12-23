# kuzlab.dev — home lab

A small home lab for networking, home automation, photos, documents and passwords. Three machines share the work: one for applications, one for routing, one for independent DNS and monitoring. The two Proxmox hosts run 16 Linux containers and 6 virtual machines.

<a href="photos/HomerackFront-2026-11.jpg"><img src="photos/HomerackFront-2026-11.jpg" alt="10-inch rack with the modem, router host, switch, patch panel and Raspberry Pi, next to an Eaton UPS" width="380"></a>

| Host | Role |
| --- | --- |
| **MSI Cubi NUC** | Proxmox VE: applications, primary DNS, backups, security monitoring, AI agents |
| **ZimaBoard 2** | Proxmox VE: OPNsense router and firewall, UniFi controller |
| **Raspberry Pi 5** | Second DNS server, and availability checks that keep working when the Cubi is down |

![Physical connections between the DSL modem, OPNsense host, switch, access point, Cubi, Raspberry Pi and UPS](diagrams/Physical_topology.png)

## How it is built

| Area | Approach |
| --- | --- |
| **[Network](docs/network-and-access.md)** | OPNsense and six VLANs. Traffic between them is denied unless a rule allows it. Remote access goes through Tailscale. |
| **[DNS, HTTPS and sign-in](docs/network-and-access.md#names-and-https)** | Two DNS servers on separate machines, Caddy for HTTPS, Authentik for single sign-on with passkeys. |
| **[Post-quantum encryption](docs/network-and-access.md#post-quantum-encryption)** | Caddy requires hybrid post-quantum key exchange for connections to the applications, and SSH prefers it. |
| **[Services](docs/services.md)** | Docker Compose inside Proxmox LXC containers, deployed by Portainer from a private Git repository. Data stays inside each LXC container. |
| **[Backups](docs/backups-and-recovery.md)** | Proxmox Backup Server with encrypted copies at home and in the cloud, and tested restores. |
| **[Monitoring and updates](docs/maintenance-and-security.md)** | Gatus, Wazuh and Grafana. An update controller takes a snapshot, installs updates and checks the service afterwards. |
| **[Home automation](HomeAssistant.md)** | Home Assistant as the smart-home platform, with Node-RED flows and ESPHome devices. |
| **[AI agents](docs/ai-agents.md)** | Coding agents that help run the lab, with limited access through a gateway that holds the keys. |

## Worth a closer look

- **[Restoring from the cloud copy alone](docs/backups-and-recovery.md#restore-tests).** A clean backup server, the cloud bucket and a saved encryption key were enough to bring a container back.
- **[AI agents without the keys](docs/ai-agents.md#access-to-the-lab).** A gateway on the server holds the credentials. Root access needs a passkey and expires after a few hours.
- **[Internet drops and a unit mix-up](TROUBLESHOOTING.md#internet-drops-during-backups).** A bandwidth limit of `30M` meant megabytes, not megabits.
- **[Three hidden faults behind one failed connection](docs/virtual-desktop-remote-access.md).** Packet captures moved the search from the mobile carrier to the router.

More: [hardware, photos and running cost](SETUP.md) · [troubleshooting notes](TROUBLESHOOTING.md) · [milestones](CHANGELOG.md)

The repository describes the main parts of the lab. It is not a complete inventory, and the configuration files are simplified examples without secrets.

Viacheslav Kuzin · [LinkedIn](https://www.linkedin.com/in/kuzin-viacheslav/)
