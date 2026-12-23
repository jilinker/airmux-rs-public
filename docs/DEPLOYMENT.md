# Docker Compose deployment and configuration

Starting with 0.5.35, install one application image and use signed web bundles, binary patches or complete program components for compatible upgrades. Upgrading from 0.5.34 keeps all 17 migrations unchanged. The image is `docker.io/jaelinker/airmux` for `linux/amd64`. The minimum upgrade version is 0.5.0. Install 0.4.x deployments into a separate empty database.

Upgrades from 0.5.31 or earlier also run migrations 0016 and 0017. Back up the database, configuration files and original encryption key. Allow extra storage and maintenance time for copying existing plans. Run the migration program included in the image. Running the SQL files alone skips the data conversion. After upgrading, sync library changes explicitly in the plan editor.

**Upgrading from a version older than 0.5.9 runs the SQL migration introduced in 0.5.9, which deletes legacy common plans, client plans, related archives and all access links without migration or compatibility support.** Accounts, node sources, nodes, administrator regions and rule sets, system settings and migration history are retained. Back up the database and preserve the original encryption key before upgrading. Recreate configurations, plans and links afterward; previous links stop working. To recover legacy plans, restore the pre-upgrade backup into a separate database and use the original key and old image.

## Checking releases

The stable channel reads the GitHub release list first. On a rate limit or temporary connection failure it checks only the latest stable attachment from the same public repository. The log records both the initial failure and the fallback result. This path cannot list older releases. Prerelease channels, invalid certificates and invalid release data never trigger this fallback. Respect the retry time shown for rate limits. For connectivity problems check DNS and HTTPS from the updater container to api.github.com, github.com and release-assets.githubusercontent.com.

## Enabling components on an existing installation

Moving from 0.5.34 requires one complete image update and one Compose change. Plan both during the same maintenance window. Application upgrades leave the updater and Compose file in place. Skip this section for a fresh installation.

1. Check that no tasks are active, prepared or awaiting recovery. Preserve the project name, absolute deployment path, original volumes, master key, credential files and custom mounts. Save the deployment files and a verified database dump outside the deployment directory. The following example uses the bundled PostgreSQL service. Back up an external database using its actual connection.

```sh
cd /srv/airmux
umask 077
backup=$(mktemp -d "$HOME/airmux-before-0.5.35.XXXXXXXX")
cp compose.yaml .env config.yaml "$backup/"
docker compose exec -T postgres sh -ec 'pg_dump -U "$POSTGRES_USER" -d "$POSTGRES_DB" -Fc' > "$backup/database.dump"
docker compose exec -T postgres pg_restore --list < "$backup/database.dump" > /dev/null
```

2. With the original Compose file and updater, select v0.5.35 and prepare the update. Start it in the maintenance window, wait for success and sign in to verify the version. The old updater writes the complete image digest to `AIRMUX_APP_IMAGE` in `.env`. For a manual upgrade with online updates disabled, verify the backup, stop the API and set this field to the complete `image` value from the verified release manifest. The API runs any required migrations at startup with the existing key.
3. Once the previous task has finished, set `AIRMUX_UPDATER_IMAGE` to the same digest reference. Merge the new mount from the matching `compose.yaml` or `compose.external.yaml`. Add `airmux-releases:` to the top-level volumes, mount `airmux-releases:/var/lib/airmux-releases:ro` on both the API and frontend, and mount `airmux-releases:/var/lib/airmux-releases` on the updater. Preserve your existing `.env` and `config.yaml`. Never run `docker compose down -v` on this installation.
4. Use the original project and directory. When enabling online updates for the first time, verify database backup access and configure `COMPOSE_PROFILES=updates`, `updater.enabled: true` and a valid shared updater credential. For manual-only deployments leave the updater disabled and omit `--profile updates` and `updater`.

```sh
docker compose --profile updates config --quiet
docker compose --profile updates pull api updater
docker compose --profile updates up -d --no-deps --force-recreate --wait --wait-timeout 180 api frontend updater
docker compose --profile updates ps
```

5. Check API health, the home page, existing accounts and the version shown in the update dialog. This mount change is a one-time step. Preserve the component volume when recreating containers or moving hosts, along with the base image, database, configuration, updater state and SSH host records. Losing the volume can cause a recreated service to start the older image version.

## Configuration ownership

| File | Responsibility |
| --- | --- |
| compose.yaml | Services, networks, dependencies, mounts, volumes, health checks and restart policy |
| .env | Images, versions, platform, project name, host ports, deployment paths and PostgreSQL initialization |
| config.yaml | Database connection, program listener, CORS, secrets, logging, initial administrator and updater settings |

The API environment only locates the program YAML. It does not override program settings from .env. Dynamic business settings belong in the database. The program rejects the previous deployment section.

## First installation

1. Install Docker and the Compose plugin. Create a dedicated directory such as /srv/airmux.
2. Obtain compose.yaml, config.yaml and .env from the same compatible release. Rename the source .env.example to .env when using source examples.
3. Replace the database password, initial administrator password, Base64 encryption key and updater token in config.yaml. Use openssl rand -base64 32 for the key and openssl rand -hex 32 for the token. Preserve the encryption key across updates.
4. Select the version in .env or pin both AIRMUX_APP_IMAGE and AIRMUX_UPDATER_IMAGE to the matching manifest image reference. Keep the component mounts and COMPOSE_PROFILES=updates. Match POSTGRES_PASSWORD to the password in database.url. Set AIRMUX_DEPLOY_DIR to the absolute deployment directory and AIRMUX_CONFIG_FILE to this YAML file.
5. Set server.allowed_origins and server.public_base_url to the actual access address. Enable server.cookie_secure for HTTPS. A fresh database requires administrator.email and administrator.password. The initial email is verified but the first login must change its password. Existing administrators are never reset by bootstrap values. Legacy administrator.username is rejected. Configure and test SMTP in System settings before inviting other accounts. Invitation login verifies the email and requires a new password.

```sh
cd /srv/airmux
chmod 600 config.yaml .env
docker compose config --quiet
docker compose pull
docker compose up -d --wait --wait-timeout 180
docker compose ps
docker compose logs --tail=50 api
```

The default host port is 8080. AIRMUX_HTTP_PORT controls the published host port; server.listen in YAML controls the internal program listener. Use 0.0.0.0 inside containers. The frontend proxy, health check and updater readiness check read the API port from YAML.

Changing .env does not rotate an existing PostgreSQL password. Rotate the actual database credential and update the application connection together. POSTGRES_PASSWORD only controls initialization.

## External PostgreSQL

Replace compose.yaml with the matching compose.external.yaml and update database.url in config.yaml. Create the external database beforehand and grant schema and migration permissions. host.docker.internal can reach a host database. Set AIRMUX_NETWORK_NAME and AIRMUX_NETWORK_EXTERNAL when joining an existing Docker network.

Online updates require AIRMUX_DATABASE_CONTAINER to identify the PostgreSQL container that can run pg_dump and pg_restore. Direct backup of a remote database without a suitable container is unsupported. Disable updater.enabled, remove updates from COMPOSE_PROFILES and perform backups and updates manually for that deployment.

## Default SSH identities and host records

In 0.5.1, key authentication can omit the private key to use the API runtime user's default identity files or SSH agent. Password authentication still requires a password. Fingerprint and known_hosts records are optional. When omitted, SSH uses existing runtime records and the persistent file selected by fetch.ssh_known_hosts_file, records a first-seen host key and rejects subsequent key changes. Supply a fingerprint or explicit record to pin the host beforehand.

Docker does not automatically read host identities. Add explicit read-only mounts for the required identity files, such as /root/.ssh/id_ed25519, to api in your private Compose configuration. Agent use requires an explicit socket mount and SSH_AUTH_SOCK. Never include private keys in distribution files. The default Compose persists /var/lib/airmux-ssh; retain that volume across upgrades.

## Updates and manual recovery

updater.enabled declares program configuration and COMPOSE_PROFILES=updates starts the updater service. Administrators open the update modal from the version badge beside the brand. Checking reads release metadata. Download and update stages and verifies the files. Read the preparation log, then use the existing restart button when ready. Web-only updates keep the API running.

The updater needs the Docker socket and a writable deployment directory at the same absolute path on the host and inside the container. Compose explicitly passes only the image repository, deployment directory, project name and database container. It does not inject the entire .env into the API or updater.

Persist /var/lib/airmux-updater. If updater.state_directory changes, adjust the Compose volume target. Mount token_file and encryption_key_file read-only in each consuming service when using file secrets. Private registry Docker credentials also require an explicit Compose mount.

| Preparation result | Download and activation |
| --- | --- |
| Web or release metadata only | Fetch the web bundle only if its digest changes. Switch the pointer atomically, verify the process and home page and restore the original pointer if verification fails. The API stays up and the database is untouched. |
| Backend change | Fetch one patch for the exact installed program digest or a complete program when no patch matches. Download changed web content separately. Reconstruct and verify in a staging directory before stopping the API, verifying the backup, switching, running migrations and checking readiness. |
| Runtime or migration change | Pull the complete image by digest. Verify database generation and all SQL files, stop the API, verify the backup, change AIRMUX_APP_IMAGE, migrate and recreate the API and frontend. |

The signed updater verifies the manifest with its embedded key during preparation and again at execution. Invalid signatures, modified payloads, incorrect mounts or unexpected running programs block execution. Legacy and local builds without a verification key use the full image flow. Component updates leave `.env` intact. Check the active version in the application. Each base version retains the five most recent component task directories and protects the active and previous releases. The host manages Docker layer caching.

Program and full-image execution failures enter needs_recovery and attempt to stop the API. A failed stop is recorded as uncertain rather than successful. With the matching new frontend and updater deployed, a task-scoped read-only channel remains available while the API is stopped. It reconnects after frontend replacement and keeps observing until failure cleanup confirms whether the API stopped. Older updaters retain the previous behavior and can only provide browser logs once the API returns. Preserve the update state, backup, encryption key and deployment files. Restore the database and original image according to the failed stage. An image rollback alone may be incompatible with migrations that already ran. Check readiness and business data after recovery. Do not bypass migration checksums or erase migration records.

The optional source tool deploy/manage.py initializes three files in a fresh directory. Its render command verifies consistency without rewriting .env. Compose users do not need this tool. docker compose config --quiet validates orchestration syntax, not the program YAML that is validated at startup.

For component recovery also inspect `componentOrigin.base`, `componentOrigin.current` and `taskId`. Preserve the volume, state and backup. The updater stores the active pointer under `/var/lib/airmux-releases/<base>`. For a failed web switch verify the live API and original directory. For a program failure confirm the API is stopped and the database and original key are correct before switching back. Only if `current` still points to the failed task, atomically restore its target to the previous directory recorded in `componentOrigin.current`. A null value means the original files were built into the image. In that case remove only the failed task’s `current` symlink and keep all release directories. Restore the matching base image and component state together.

For recovery inspect phase, steps, backup and sourceImage in the persistent state.json and confirm the real container state. Keep the original local image and validate the dump using pg_restore --list before restoring. If migrations ran, restore the verified dump to a separate empty database, verify it, then switch config.yaml and the original image in .env together. Preserve the failed database for investigation. After readiness, login and business checks succeed, the operator can archive the completed update state. Do not clear needs_recovery from the browser.

## Enabling detailed progress and read-only observation

Deploy a matching API, frontend and updater together. Application updates keep the running updater in place. During a maintenance window with no active or recovery-required task, preserve the state volume and backup, set AIRMUX_UPDATER_IMAGE in .env to the verified release digest, and recreate updater and frontend. Never recreate the updater during backup or migration. Use the Release attachment for the exact digest.

The same-origin /updates/observe route only accepts a one-day, task-scoped read-only credential issued through the administrator API. It exposes no updater control token, image manifest or backup path and cannot check, download or restart updates. The same browser tab keeps this credential and its last safe snapshot in sessionStorage; refreshing while the API is unavailable restores /update-progress without granting management access. Logout and account changes clear local observation data. Expired credentials or evicted tasks require signing in again once the service returns.

Progress shows actual downloaded bytes, completed layers, cached layers and extraction activity. Unknown totals have no estimated percentage. Docker config.json and credential helpers remain the source of registry authentication. The existing state volume retains the latest five update records; release checks preserve them. High-frequency bytes update a snapshot instead of adding log rows. Each task retains at most 200 key events and marks truncation. Database backup retention and manual recovery remain unchanged.
