# AI Agents

AI coding agents help maintain the lab and its private website, and run a set of recurring jobs.

[Overview](../README.md) · [What Workbench does](workbench.md) · [How Workbench works](workbench-internals.md)

| | T3 Code | Workbench |
| --- | --- | --- |
| **Purpose** | Interactive work on infrastructure and code | Recurring jobs and queued assignments |
| **Runs in** | Its own container | Its own VM in a separate VLAN |
| **Origin** | Third-party application, self-hosted | Built for this lab with AI coding tools |
| **Access to the lab** | Through a gateway | Selected applications only, no server administration |

Among the agents, Claude is the main one. Codex and Gemini mainly provide second opinions.

## Access to the lab

An agent that administers servers would normally need keys to them. Here a gateway holds them, and the agent cannot read them.

```mermaid
flowchart LR
    Agent["Agent in its container"] --> Gateway["Gateway on the Cubi<br/>holds the credentials"]
    Gateway -->|"read only"| PVE["Proxmox"]
    Gateway -->|"branches, pull requests, merges"| Git["Private Git"]
    Gateway -->|"listed operations"| API["Service APIs"]
    Owner["Owner, with a passkey"] -->|"opens for a limited time"| Window["Administration window"]
    Agent -.-> Window
    Window -->|"root commands"| Hosts["Hosts and containers"]
```

- **Always available:** reading the state of Proxmox, and changing files in Git through pull requests. Sensitive files need the owner's approval; direct changes to the main branch are rejected.
- **Trusted agents only:** a fixed list of service API calls, each one logged.
- **Administration window:** root commands and changes that could cut off access, such as firewall or DNS. It opens with a passkey and expires after a few hours.
- **Hidden from agents:** sign-in data and SSH keys. Agents from less trusted providers also run in an isolated sandbox.

## Rules for models

- Important work is checked by a model from a different vendor.
- Models that analyse documents or release notes have no access to tools. Ordinary code checks their answer before anything is changed.

## Who does what

The owner designs the setup, decides what changes and sets the limits for access. AI agents write most of the custom code and documentation and carry out many of the changes. Responsibility for the running system stays with the owner.
