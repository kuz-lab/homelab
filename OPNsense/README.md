# Firewall policy

Which network may reach what, summarised from the OPNsense rules of December 2026. Other traffic between these networks is blocked.

[Overview](../README.md) · [Network and access](../docs/network-and-access.md)

| From | To other internal networks | To the internet |
| --- | --- | --- |
| **Trusted** | Web applications through Caddy, DNS, Home Assistant, all IoT devices. Management interfaces of the hosts and the router only from one computer. | Everything |
| **Servers** | IoT devices only from Home Assistant. Management interfaces only from the services that need them, such as Caddy and monitoring. | Web and time; a few more ports for single services, such as mail |
| **IoT** | DNS, and Home Assistant on selected ports | Web and time; a few devices have extra ports for their cloud service |
| **Guest** | DNS | Web and time |
| **Management** | SSH from the jump host; metrics, security agents and sign-in | Web and time |
| **Automation** | DNS, the web proxy and the security server | Web and time |

## How the rules are built

Every network follows the same order. The first matching rule decides:

1. Allow what is needed, from one source to one destination and port.
2. Block and log all other traffic to private addresses.
3. Allow the internet, for most networks limited to web and time.

Hosts and groups are defined as aliases, so an address changes in one place. DNS is one example: a single alias covers both servers.
