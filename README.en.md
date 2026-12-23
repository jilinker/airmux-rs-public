# Airmux RS

[简体中文](README.md) · **English**

Manage subscription sources and manual nodes, then compose one base configuration with multiple feature configurations to generate Mihomo YAML or native Loon configurations. Includes private per-user resources, configuration sharing and independent imports, invitation login, remote rules, cached subscription links and Docker Compose updates.

**Rust API · Vue 3 · PostgreSQL 17 · Docker / linux/amd64**

[Releases](https://github.com/jilinker/airmux-rs-public/releases/latest) · [Docker Hub](https://hub.docker.com/r/jaelinker/airmux) · [Deployment](docs/DEPLOYMENT.md)

This repository distributes installation examples, version manifests and release notes. Source code is maintained privately.

Download matching compose.yaml, config.yaml and .env into a separate directory such as /srv/airmux. Replace the database and administrator passwords, stable encryption key, updater token, public URL and absolute deployment path.

```sh
cd /srv/airmux
chmod 600 config.yaml .env
docker compose config --quiet
docker compose up -d --wait
docker compose ps
```

The image is `docker.io/jaelinker/airmux:v0.5.35`. The default HTTP port is 8080. The first administrator must change the initial password. Use compose.external.yaml for an existing PostgreSQL server. See the deployment guide for configuration ownership and recovery.

Version 0.5.0 introduces a new database generation. Direct upgrades from 0.4.x are unsupported: install into a separate empty database and preserve the old database and encryption key. Later versions use incremental SQL migrations.

**Upgrading from a version older than 0.5.9 to this release runs the 0.5.9 migration, which deletes all legacy common plans, client plans, related archives and access links without migration.** Accounts, sources, nodes, administrator reference data and system settings are retained. Back up the database and preserve the original encryption key before upgrading, then recreate configurations, plans and links.

Administrators prepare updates from the version badge and choose when to activate them. Web-only updates keep the API running. Program updates use a matching patch or a complete program and retain the verified backup procedure. Runtime or migration changes use the complete image. Existing installations need a [one-time update of the application, updater and shared volume](docs/DEPLOYMENT.md#enabling-components-on-an-existing-installation).

Loon validation is deferred in this round. Verify actual SMTP delivery and SSH server connections in your deployment. Version-specific release notes state the verified scope.
