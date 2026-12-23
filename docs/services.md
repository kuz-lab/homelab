# Services

[Overview](../README.md) · [Hardware and setup](../SETUP.md) · [Backups](backups-and-recovery.md)

## Everyday use

| Service | Purpose |
| --- | --- |
| [Home Assistant](../HomeAssistant.md) and Node-RED | Smart-home platform and automation flows |
| [Immich](../Immich/Immich.md) | Photo and video library with phone backup |
| Paperless-ngx | Document archive with text recognition and search |
| Vaultwarden | Password manager |
| Actual Budget | Budget and transactions |

Homepage is the start page. A separate private website, built for this lab, collects dashboards, reports and results from the AI agents.

## Infrastructure

| Service | Purpose |
| --- | --- |
| OPNsense | Routing, firewall and Tailscale |
| UniFi | Switch and Wi-Fi management |
| Technitium DNS | Internal names and ad blocking, on two machines |
| [Caddy](../Caddy/Caddy.md) | HTTPS for the web applications |
| Authentik | Single sign-on with passkeys |
| Gitea and Portainer | Private Git server, and deployment of Docker stacks from it |
| [Proxmox Backup Server](backups-and-recovery.md) | Encrypted, deduplicated backups |
| [Gatus, Wazuh, Beszel, Grafana](maintenance-and-security.md#monitoring) | Availability, security events, host load and metrics |
| [T3 Code and Workbench](ai-agents.md) | AI agents: interactive work and recurring jobs |

## How services are deployed

- **One LXC container per service or small group.** Docker Compose runs inside it.
- **Configuration in Git.** Portainer deploys the Compose files from a private Gitea repository, with images pinned to exact versions.
- **Data inside the LXC container.** Databases, uploads and settings stay together, so one backup restores the whole service.

## Compose examples

Simplified examples. Paths, credentials and image versions need to be set before use.

[Paperless-ngx](../Paperless/docker-compose.yml) · [Immich](../Immich/docker-compose.yml) · [Actual Budget](../Actual/docker-compose.yml) · [Node-RED](../Node-RED/docker-compose.yml) · [Homepage](../Homepage/docker-compose.yml) · [Grafana](../Metrics/docker-compose.yml) · [InfluxDB 3](../Metrics/influxdb3-compose.yml) · [Caddy](../Caddy/docker-compose.yml)
