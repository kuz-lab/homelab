# Network and Access

[Overview](../README.md) · [Hardware](../SETUP.md) · [Services](services.md)

```mermaid
flowchart TD
    Internet["Internet"] --> Modem["DrayTek Vigor 167<br/>Bridge mode"]
    Modem --> Router["ZimaBoard<br/>OPNsense: routing, firewall, Tailscale<br/>UniFi controller"]
    Remote["Devices away from home"] -. "Tailscale" .-> Router

    Router --> Switch["UniFi USW-Lite-8-PoE"]
    Switch --> Cubi["Cubi<br/>Applications, primary DNS,<br/>backups and AI agents"]
    Switch --> Pi["Raspberry Pi<br/>Second DNS and monitoring"]
    Switch --> AP["UniFi U7 Lite"]
    AP --> WiFi["Personal devices · IoT · Guests"]
```

## VLANs

| Network | VLAN | Purpose |
| --- | --- | --- |
| Management | 99 | Router, Proxmox hosts, backup server and network equipment |
| Servers | 40 | Applications and supporting services |
| Trusted | 10 | Personal computers and phones |
| IoT | 20 | Smart-home devices |
| Guest | 30 | Guest Wi-Fi with internet access only |
| Automation | 50 | [Workbench](workbench.md) (AI jobs), with limited access to the rest of the lab |

Traffic between networks is denied by default, and each exception is a separate rule. [Which network may reach what](../OPNsense/README.md)

## Names and HTTPS

- **DNS.** Technitium DNS runs on the Cubi and on the Raspberry Pi. Most devices receive both addresses.
- **HTTPS.** Names under `kuzlab.dev` lead to [Caddy](../Caddy/Caddy.md), which forwards requests to the right service. Certificates are validated through DNS, so no port has to be opened to the internet.
- **Behind the proxy.** Traffic from Caddy to the applications on other machines is encrypted too, and Caddy checks their certificates.
- **Sign-in.** Authentik provides single sign-on with passkeys for the applications connected to it.

## Post-quantum encryption

Encrypted traffic can be recorded today and decrypted later, once quantum computers are capable of it. Hybrid key exchange protects against this by combining a classical method (X25519) with a post-quantum one, usually ML-KEM.

| Connection | Status |
| --- | --- |
| Caddy to applications on other machines | Hybrid only; Caddy offers no classical method |
| SSH from the Mac to the servers | Hybrid preferred, and confirmed on all 20 machines tested |
| Tailscale | Hybrid between devices that support it; the router does not yet |
| File shares between machines (NFS, SMB) | Encrypted, but classical |

This covers the key exchange. Certificates still use classical signatures.

## Access

| Task | Path |
| --- | --- |
| Opening an application | Its HTTPS address, through Caddy |
| Managing a machine | SSH from the Mac, with the Cubi as a jump host |
| Connecting from outside | Tailscale; there are no port forwards from the internet |
| Working without the network | Proxmox console |
| Changes made with AI agents | A [gateway with limited access](ai-agents.md#access-to-the-lab) |

## When something fails

| Failure | What still works |
| --- | --- |
| Cubi | Internet, Wi-Fi, Tailscale and DNS. The Raspberry Pi sends alerts. |
| ZimaBoard | Devices within the same network |
| Internet | Local services. Healthchecks.io notices the missing check-in and sends an alert. |
| Caddy or DNS | Direct addresses and the Proxmox console |
