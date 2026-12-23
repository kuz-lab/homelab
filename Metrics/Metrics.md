# Metrics: Grafana and InfluxDB

Grafana shows how power use, temperatures and system load change over time. InfluxDB 3 stores the measurements.

[Overview](../README.md) · [Monitoring and updates](../docs/maintenance-and-security.md)

Home Assistant sends energy, climate and air-quality data; the Proxmox hosts send their own system metrics. The dashboards answer simple questions: how much power the lab uses, when the load rises, and whether a change made a difference. The [running cost](../SETUP.md#running-cost) comes from here.

Example files: [Grafana](docker-compose.yml) · [InfluxDB 3](influxdb3-compose.yml). Credentials, storage paths and exposed ports need to be reviewed before use.
