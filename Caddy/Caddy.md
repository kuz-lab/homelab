# Caddy

Caddy is the web entry point of the lab. It provides HTTPS for internal names and forwards requests to the applications.

[Overview](../README.md) · [Network and access](../docs/network-and-access.md)

Certificates are validated through the Cloudflare DNS API. The check asks public DNS servers directly, because internal DNS can hide the records.

## What went wrong

- **The module that disappeared.** A package upgrade replaced the custom build with a standard one, without the Cloudflare module. A Docker image that includes the module solved this.
- **The certificates that disappeared.** Recreating the Docker container without a persistent `/data` directory deleted all certificates and the ACME account.
- **The check that was skipped.** Some internal routes used `tls_insecure_skip_verify`, which encrypts the connection without checking who answers. Each route now accepts only the certificate of its own service.

## Example files

[Caddyfile](Caddyfile) · [Compose file](docker-compose.yml)
