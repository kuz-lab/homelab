# Hardware and Setup

[Overview](README.md) · [Network](docs/network-and-access.md) · [Services](docs/services.md)

![Rack with network equipment, labelled patch panel, Raspberry Pi and Eaton UPS](photos/HomerackFront-2026-11.jpg)

## Hardware

| Device | Hardware | Role |
| --- | --- | --- |
| Cubi | MSI Cubi NUC 1M, Intel Core 5 120U, 40 GB DDR5, 1 TB NVMe and 1 TB SATA SSD | Proxmox applications host |
| ZimaBoard | ZimaBoard 2, Intel N150, 16 GB RAM, 512 GB NVMe, two 2.5 GbE ports | Proxmox network host |
| Raspberry Pi | Raspberry Pi 5, 8 GB RAM, 512 GB USB SSD | Second DNS server and independent monitoring |
| Modem | DrayTek Vigor 167 | DSL modem in bridge mode |
| Switch | UniFi USW-Lite-8-PoE | Wired connections, PoE and VLANs |
| Access point | UniFi U7 Lite | Wi-Fi for personal, smart-home and guest devices |
| UPS | Eaton Ellipse PRO 650 | Backup power, monitored by the Cubi |
| Zigbee and Thread | SMLIGHT SLZB-MR5U | Zigbee coordinator and Thread Border Router |
| Rack | Waveshare HomeRack 8U, 10-inch | Network equipment and hosts |

## Where things run

| Location | Main services |
| --- | --- |
| Cubi — containers | Immich, Paperless-ngx, Node-RED, Actual Budget, Vaultwarden, Gitea, Caddy, Authentik, Homepage, Grafana, primary Technitium DNS, [T3 Code](docs/ai-agents.md) |
| Cubi — virtual machines | Home Assistant OS, Wazuh, Proxmox Backup Server, [Workbench](docs/workbench.md) |
| ZimaBoard | OPNsense and UniFi; a standby backup server, normally off |
| Raspberry Pi | Second Technitium DNS and Gatus |

Work on the Cubi does not interrupt routing, Wi-Fi or remote access, because they run on the ZimaBoard. All machines still share one switch and one UPS.

## Running cost

In October 2026 the whole rack used 50 kWh, about **€13** at €0.25 per kWh, measured at the wall and including the UPS.

![Homelab electricity use and running cost in October 2026](screenshots/Homelab-energy-2026-10.png)

## Homepage

[![The top of Homepage with the three-host resource panel, daily-use links and network cards](screenshots/Homepage-2026-11-preview.png)](screenshots/Homepage-2026-11.png)

Homepage is the entry page for the lab, with a custom panel for the resources of all three hosts. The screenshot is from November 2026. [Full page](screenshots/Homepage-2026-11.png)

## Workspace

![Workspace with two monitors, a MacBook, an e-paper display and a CO2 monitor](photos/Workplace-2026-11.jpg)

The e-paper display shows [Home Assistant](HomeAssistant.md) data through ESPHome. The Aranet4 next to it measures CO₂.
