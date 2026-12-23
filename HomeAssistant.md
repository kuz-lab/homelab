# Home Assistant

Home Assistant is the smart-home platform of the lab. It runs as a VM on the Cubi and connects devices from different vendors and radio networks. More complex flows run in Node-RED.

[Overview](README.md) · [Services](docs/services.md)

## Devices

| Connection | Role |
| --- | --- |
| Zigbee and Thread | One SMLIGHT SLZB-MR5U serves both networks |
| Bluetooth | [ESPHome proxies](HomeAssistant/esphome/ble-proxy.yaml) extend the range |
| Wi-Fi | An [ESPHome e-paper display](HomeAssistant/esphome/epaper.yaml) shows selected data on the desk |

## Principles

- **The calendar sets the rhythm.** The main schedules follow a calendar edited on the phone.
- **Manual control has priority.** A radiator switched off by hand, for example, stays off.
- **It helps the lab too.** If the internet connection cannot be restored in software, a smart plug restarts the modem. [The story behind it](TROUBLESHOOTING.md#internet-drops-during-backups)

The dashboards include a 3D view of the apartment. An [earlier screenshot](screenshots/HAOS.png) shows a previous version.

## A sensor that went silent

A presence sensor with a nearly empty battery kept reporting its last state for weeks. Once availability tracking was switched on, it showed as unavailable, and the bathroom light stopped switching off: the automation was waiting for an explicit "off". It now accepts any state other than "on".
