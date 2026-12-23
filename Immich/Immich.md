# Immich

Immich is the photo and video library: automatic backup from the phone, a web gallery and search, with the originals stored at home.

[Overview](../README.md) · [Backups and recovery](../docs/backups-and-recovery.md)

It runs with Docker Compose in its own container on the Cubi. Caddy provides HTTPS, and Authentik handles sign-in, also in the iPhone app.

Photos, database and settings live in the same container and share one backup. This matters because albums and recognised faces exist only in the database; the photo files alone would not bring them back.

The [Compose file](docker-compose.yml) is a reference example. Use the file from the matching Immich release for a real installation.
