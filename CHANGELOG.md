# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- **`sonarqube:26.11.0.134175-community` moved to `sonarqube:26.12.0.136340-community`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.9.32] - 2026-12-18

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:941d9c397e4e…` to `sha256:a1e9a176df27…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.31] - 2026-12-16

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:dfa0119fead6…` to `sha256:941d9c397e4e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:17-alpine` was rebuilt upstream**; the pin moved from `sha256:97697239e419…` to `sha256:92cf783251e1…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.30] - 2026-12-11

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:e7db1d52872c…` to `sha256:dfa0119fead6…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.29] - 2026-12-08

### Security

- **`postgres:17-alpine` was rebuilt upstream**; the pin moved from `sha256:526f86d93c6e…` to `sha256:97697239e419…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.28] - 2026-12-08

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:00c9734983e7…` to `sha256:e7db1d52872c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **ShellCheck 0.12.0 no longer fails this template's CI.** The test scripts had `grep -q` at the end of a pipe under `pipefail`. `grep -q` quits at the first match, the producer can then die of SIGPIPE, and the pipeline's exit code becomes a race: a check could fail or pass by timing. They now read the whole stream (`grep PATTERN >/dev/null`), which keeps the same meaning without the race (ShellCheck SC2337). The lint job runs ShellCheck 0.12.0 pinned by digest instead of `:stable`, so a new ShellCheck arrives as a refresh on a branch and not as a red main.

## [1.9.27] - 2026-12-03

### Security

- **`sonarqube:26.11.0.134175-community` was rebuilt upstream**; the pin moved from `sha256:f5be5543cbce…` to `sha256:4eb61cc5067d…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Changed

- **Traefik 3.7 moved to 3.8.** Traefik 3.7 left support on 2026-11-23; 3.8.0 is the supported line. The pin moved from `3.7` to `3.8@sha256:00c9734983e7…` (the multi-arch index digest, checked against Docker Hub). Nothing in this template's Traefik configuration is on the 3.8 migration list: the changes are to the Kubernetes Gateway API and Ingress-NGINX providers, wildcard ACME hosts, BasicAuth passwords over 1024 bytes and path-sanitising edge cases. Deployment Verification runs the stack on it.

## [1.9.26] - 2026-12-02

### Security

- **`sonarqube:26.11.0.134175-community` was rebuilt upstream**; the pin moved from `sha256:7b2296713a92…` to `sha256:f5be5543cbce…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.25] - 2026-11-24

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:b7b1b31e6440…` to `sha256:649c6476d4c4…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.24] - 2026-11-21

### Security

- **`sonarqube:26.11.0.134175-community` was rebuilt upstream**; the pin moved from `sha256:c3c729d9d797…` to `sha256:7b2296713a92…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.23] - 2026-11-21

### Security

- **`sonarqube:26.11.0.134175-community` was rebuilt upstream**; the pin moved from `sha256:65541accbdb9…` to `sha256:c3c729d9d797…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.22] - 2026-11-20

### Security

- **`postgres:17-alpine` was rebuilt upstream**; the pin moved from `sha256:d3244e8ce3f1…` to `sha256:526f86d93c6e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.21] - 2026-11-14

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:c1ea95f3b3ea…` to `sha256:b7b1b31e6440…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.20] - 2026-11-13

### Security

- **`postgres:17-alpine` was rebuilt upstream**; the pin moved from `sha256:3540c0362c80…` to `sha256:d3244e8ce3f1…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`sonarqube:26.11.0.134175-community` was rebuilt upstream**; the pin moved from `sha256:1ce197471f5f…` to `sha256:65541accbdb9…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.19] - 2026-11-12

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:f4bb143d1135…` to `sha256:c1ea95f3b3ea…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **An index pushed again over the same build is no longer reported as drift.** The daily pin check compared each pin with the digest the tag's index has now and failed on any difference, so a publisher re-pushing the index over the very same images (a platform added, an attestation rewritten) turned it red for an image nobody rebuilt, and no pin would ever move to turn it green. It now also compares the linux/amd64 build under both digests, the one CI runs and proves: the same build passes with a notice naming both digests, a new build fails as drift exactly as before, and a build that cannot be read still fails.

## [1.9.18] - 2026-11-08

### Security

- **`sonarqube:26.10.0.133078-community` moved to `sonarqube:26.11.0.134175-community`.** SonarSource's notice for 26.10.0.133078 and earlier: they "trust compromised eMudhra certificate authorities". The 26.11 Docker image "no longer trusts emSign ECC Root CA - G3". The notice also names AAA Certificate Services, which cross-signed the same keys, and the 26.11 note does not say that root is gone.

### Upgrading

- **SonarQube now refuses to start on a nearly full disk.** From 26.11 it checks the volume that holds its Elasticsearch data and stops "if the free space is below 10% of the disk size, or below 150 GB on disks larger than 1.5 TB". Check `df` on the host before you pull.
- **The Ruby, Rust and Scala analyzers are gone from Community Build, and so are the advanced reliability rules for Java and Python.** Their rules leave every quality profile, and their issues close on the next analysis.
- **Migrate Security Hotspots only on 26.11 or later**, if you plan to (`api/hotspots/migrate_to_issues`). On 26.9 and 26.10 a known issue reopens hotspots you marked Safe or Fixed.

## [1.9.17] - 2026-11-06

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:68ae5fe5b64c…` to `sha256:f4bb143d1135…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:17-alpine` was rebuilt upstream**; the pin moved from `sha256:266d3c257594…` to `sha256:3540c0362c80…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.16] - 2026-11-04

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:e9338a01a433…` to `sha256:68ae5fe5b64c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.15] - 2026-10-31

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:1336e85aaed2…` to `sha256:e9338a01a433…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.14] - 2026-10-30

### Security

- **`sonarqube:26.10.0.133078-community` was rebuilt upstream**; the pin moved from `sha256:aa0d41212704…` to `sha256:f95aaa9016dd…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.13] - 2026-10-27

### Security

- **`sonarqube:26.10.0.133078-community` was rebuilt upstream**; the pin moved from `sha256:0b3408443fb6…` to `sha256:aa0d41212704…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.12] - 2026-10-27

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:c8a121e4bb13…` to `sha256:1336e85aaed2…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.11] - 2026-10-26

### Security

- **`postgres:17-alpine` was rebuilt upstream**; the pin moved from `sha256:eee6c6e1b089…` to `sha256:266d3c257594…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.10] - 2026-10-23

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:22a759fb803a…` to `sha256:c8a121e4bb13…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:17-alpine` was rebuilt upstream**; the pin moved from `sha256:1bcc18d81671…` to `sha256:eee6c6e1b089…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.9] - 2026-10-22

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:6d3e069ee484…` to `sha256:22a759fb803a…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:17-alpine` was rebuilt upstream**; the pin moved from `sha256:b0f9560a2de0…` to `sha256:1bcc18d81671…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.8] - 2026-10-21

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:0f6150202bc1…` to `sha256:6d3e069ee484…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.7] - 2026-10-17

### Security

- **`sonarqube:26.10.0.133078-community` was rebuilt upstream**; the pin moved from `sha256:2e378f7852b6…` to `sha256:0b3408443fb6…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.6] - 2026-10-16

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:1daf7eb7aa88…` to `sha256:0f6150202bc1…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.5] - 2026-10-16

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:575fa15b1350…` to `sha256:1daf7eb7aa88…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.4] - 2026-10-15

### Changed

- **`sonarqube:26.9.0.129388-community` moved to `sonarqube:26.10.0.133078-community`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Added

- **The upgrade drill starts SonarQube's database migration, the way the README now tells an operator to.** SonarQube 26.10 changes the schema of a 26.9 database and, after the upgrade, waits in maintenance until someone starts the migration with `POST /api/system/migrate_db`. In maintenance its healthcheck fails and Traefik stops routing to it, so the step has to run inside the container. CI waited for `UP` that could not come, and the 26.10 refresh was reverted on 2026-10-13 and 2026-10-14. The README's Updating section gives the commands; the drill runs them when the server asks and only then.

- **CI fails on an anonymous volume.** A `VOLUME` an image declares and no mount covers becomes an anonymous volume: never backed up, and replaced by an empty one on `down`/`up`. The deployment verification now inspects every container it starts and fails on one, unless `.github/anonymous-volumes` lists it with the reason. GLPI's data lived in exactly such a volume from 2026-08-31 to 2026-10-11.

### Fixed

- **The clean-machine drill starts the same migration after it restores the previous release's database.** Restoring a 26.9 database onto 26.10 left SonarQube in maintenance, unhealthy, for the drill's full 15 minutes (found on 15 October by a run on the Ubuntu 26.04 runner image, though the image had nothing to do with it). `tests/sonarqube-migrate-if-asked.sh` now holds the step for both checks, and the README's restore section says an operator meets it too.

## [1.9.3] - 2026-10-09

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:b588cb566045…` to `sha256:575fa15b1350…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.2] - 2026-10-07

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:24841fe2de73…` to `sha256:b588cb566045…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **`update.sh` no longer stops without a word when a release adds a variable and no compose file requires one.** The search for `${VAR:?}` came back empty, and under `pipefail` that empty result ended the script with status 1 right after it listed the new variables.
- **`update.sh` stops on a `.env` it cannot read, before the checkout.** It used to fall through: every new required variable read as "not set", or, with none, the tree moved to the new tag and `docker compose up` failed on the permission. Now it names the file, its owner and mode, and changes nothing.

## [1.9.1] - 2026-10-02

### Security

- **`sonarqube:26.9.0.129388-community` was rebuilt upstream**; the pin moved from `sha256:4905574ab858…` to `sha256:c0f1160bccfa…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.0] - 2026-09-26

### Added

- **Traefik's timeouts on the HTTPS entry point can be set from `.env`.**
  `TRAEFIK_READ_TIMEOUT`, `TRAEFIK_WRITE_TIMEOUT` and `TRAEFIK_IDLE_TIMEOUT`
  default to Traefik's own values (60s, 0s, 180s), so nothing changes unless
  you set them. Traefik reads its static configuration from one source, here
  the command in the compose file, and an override file can only replace that
  command whole; a variable is the way to tune it and keep taking updates.
  The same change was asked for in the [Keycloak template](https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose), and every template in the fleet gets it at once.

## [1.8.6] - 2026-09-26

### Security

- **`sonarqube:26.9.0.129388-community` was rebuilt upstream**; the pin moved from `sha256:58b068af30bd…` to `sha256:4905574ab858…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.5] - 2026-09-23

### Fixed

- **The application data restore merged instead of restoring.** It cleared
  `/bitnami/sonarqube/`, a path this stack does not have, then unpacked the
  archive over the live `/opt/sonarqube/data`, so files created after the
  backup survived it. The database restore carried the database name, user
  and backup directory as literals, wrong for any `.env` that sets them
  differently.
  Both scripts now take every path, name and credential from the running
  backups container, accept the backup file name as an argument, stop the
  application while they work and start it again whatever happens, and CI
  runs them: a marker written after a backup must be gone once that backup
  is restored, for the database and for the application data. The tests
  used to restore with their own copy of the commands, which is how the
  shipped scripts could drift while every run was green.

### Changed

- **The freshness check has its own workflow, Pin Freshness.** It ran inside Deployment Verification, whose badge is the one at the top of this README. Across the fleet, nine red runs in ten were a pin one version behind - which the fleet's triage moves within the day - and a reader cannot tell that from a stack that does not boot. The badge now says whether the stack boots. The job itself is unchanged.

## [1.8.4] - 2026-09-21

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:1c32e7c36820…` to `sha256:24841fe2de73…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:17-alpine` was rebuilt upstream**; the pin moved from `sha256:f02121de6f74…` to `sha256:b0f9560a2de0…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.3] - 2026-09-18

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:f86a2cab1b5c…` to `sha256:1c32e7c36820…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:17-alpine` was rebuilt upstream**; the pin moved from `sha256:18cfe3ef5e68…` to `sha256:f02121de6f74…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.2] - 2026-09-16

### Security

- **`sonarqube:26.9.0.129388-community` was rebuilt upstream**; the pin moved from `sha256:aa7146fd72ef…` to `sha256:58b068af30bd…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.1] - 2026-09-10

### Security

- **`sonarqube:26.9.0.129388-community` was rebuilt upstream**; the pin moved from `sha256:62930c7f5105…` to `sha256:aa7146fd72ef…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.0] - 2026-09-07

### Added

- **`update.sh`: move between release tags on purpose.** It updates to the latest release (a combination this repository's CI has booted and smoke-tested), refuses to cross a major version unattended, refuses to run over local changes, and names any new required variable before anything has moved. `--dry-run` says what would happen.

  finished backup would have, and it is the newest one, which is exactly what
  the restore script and the end-to-end test pick. Every backup is now written
  to `<name>.partial` and renamed only after the dump succeeds, so the real
  name never exists unless the file behind it is complete. Verified by killing
  a dump in flight: before, the restore path selected a file that failed
  `gzip -t`; after, it finds nothing to select.

## [1.6.0] - 2026-09-04

### Added

- **A shutdown grace period for PostgreSQL.** Docker stops a container with
  SIGTERM and ten seconds, then SIGKILL. That default is not always enough:
  PostgreSQL has a checkpoint to write, MariaDB has InnoDB to flush, and Redis
  saves its dataset on the way out. Killed halfway, the next start does crash
  recovery, and a Redis holding another application's file locks leaves them
  behind for a person to clear by hand. Sixty seconds now, overridable per
  service with `<PREFIX>_STOP_GRACE_PERIOD` in `.env`. The backup sidecar is
  deliberately left alone: its failure mode is a truncated dump file, which a
  longer grace period does not fix.

## [1.5.0] - 2026-09-03

### Added

- **Per-image version overrides.** Every pin in the `x-images` block is
  now `${<PREFIX>_IMAGE_TAG:-repo:${<PREFIX>_IMAGE_VERSION:-tag@sha256:digest}}`.
  Set `<PREFIX>_IMAGE_VERSION` in `.env` to run a different version of one
  image while every other pin stays as tested (Compose pulls that tag
  without a digest), or `<PREFIX>_IMAGE_TAG` to replace the whole
  reference as before. A deployment that sets neither is unchanged. The
  freshness job, the Trivy matrix and the fleet digest automation resolve
  the nested default before reading a pin. Needs Docker Compose v2.5 or
  newer (2022): v2.0 to v2.4 leave the inner `${...}` unexpanded and
  `docker compose up` fails with an invalid reference instead of
  deploying something unexpected.

### Changed

- `sonarqube` 26.8.0-community to 26.9.0-community.

## [1.4.0] - 2026-09-02

### Security

- **Container hardening.** Every service runs with
  `security_opt: no-new-privileges:true` (no privilege escalation via
  setuid binaries even if a process escapes its initial capability
  set). Infrastructure containers (the reverse proxy, databases,
  caches, backups) drop every Linux capability and add back only what
  their entrypoints need (bind :80/:443, chown a data directory, drop to
  the service user). Application containers keep the default capability
  set: upstream images assume it, and a wrong guess there is a boot loop
  in production, not a hardening win. CI boots the stack under these
  settings on every push.

## [1.3.0] - 2026-09-02

### Added

- **Resource limits on every service, as `.env`-overridable defaults.**
  Each service now carries memory and CPU limits plus reservations
  (`<SERVICE>_MEMORY_LIMIT`, `_CPU_LIMIT`, `_MEMORY_RESERVATION`,
  `_CPU_RESERVATION`, defaults listed in `.env.example`). Set any of
  them in `.env` and the override survives every `git pull`. The
  defaults are what CI boots the stack under, so they are known to be
  enough for a fresh install; raise a limit if a service is OOM-killed
  under your real load (`docker inspect` shows `OOMKilled=true`).

## [1.2.1] - 2026-09-02

### Fixed

- `tests/e2e-backup-restore.sh` hardened against what the first CI runs
  across the fleet surfaced: no `grep -q` on a `docker logs` pipe (with
  `pipefail`, grep exiting early failed the whole pipeline on long
  logs); the dump content check scans the whole dump instead of its
  first 80 lines; content and restore are judged on a backup taken
  after the marker exists; containers are resolved through
  `docker compose ps -q` so a `container_name` override cannot break
  the lookup; the fake-old prune file uses `touch -t`, which BusyBox
  accepts.

## [1.2.0] - 2026-09-02

### Fixed

- **A file changing while the data archive is written no longer marks
  the backup as failed.** GNU `tar` exits 1 when a live application
  touched a file mid-read; the archive is complete and usable. The loop
  now treats exit 1 as success (noting it in the log line) and only a
  real `tar` failure (exit 2) produces `FAILED`. CI's archive check now
  reads the file name from the `backup OK` log line instead of racing an
  archive that may still be being written.

### Added

- **`tests/e2e-backup-restore.sh`**: seven end-to-end scenarios against
  the live stack, run by CI on every push and by you locally: the
  required-variable guard fires, a backup is produced, it is a readable
  archive with real dump content (and a readable data `tar.gz` where the
  stack has one), a database outage is reported as `FAILED`, **restore
 replaces database state** (a marker row inserted after the
  baseline backup is gone after restoring it), and pruning removes only
  old files.

## [1.1.0] - 2026-09-02

### Fixed

- **A failed database dump no longer produces a silent, corrupt backup.**
  The old loop piped the dump into `gzip` and only checked `gzip`'s exit
  status, so a dump that failed halfway (database down, wrong password,
  disk full) still left a small `.gz` that looked like a backup. The loop
  now runs with `pipefail`, logs `Database backup OK: <file> (<bytes>
  bytes)` or `Database backup FAILED` per cycle, keeps a failed dump as
  `<file>.failed` for diagnosis, and prunes only its own files. Retention
  set to `0` disables pruning instead of deleting everything.

### Added

- CI now waits for the first backup cycle and proves the produced
  archive is readable and contains a real dump header (plus a readable
  `tar.gz` for the data backup where the stack has one).

## [1.0.0] - 2026-09-01

First semver release. Brings this template to the fleet standard established
in [keycloak-traefik-letsencrypt-docker-compose](https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose)
v1.2.0.

### Changed

- **SonarQube 26.2 → 26.8.0 community build**, Traefik 3.2 → 3.7:
  3.7 talks to Docker Engine 29 natively, so the `DOCKER_API_VERSION=1.47`
  workaround is gone. PostgreSQL stays on 17-alpine, now digest-pinned.
- **All images pinned by `tag@sha256:digest`** in the compose `x-images`
  block; `.env` now carries only secrets and deliberate overrides.
- **SMTP is off by default**: set the `SONARQUBE_SMTP_*` variables to
  enable outgoing mail.

### Fixed

- **The container healthcheck could never pass**: it called `wget`, which
  the sonarqube image does not ship (it has `curl` only). A permanently
  unhealthy container is removed from Traefik load balancing, so every
  request through the proxy returned 404 while SonarQube itself was
  operational. The healthcheck now uses `curl`.
- Backup-loop variables are `$$`-escaped so the container shell resolves
  them at runtime; shellcheck findings in both restore scripts.

### Security

- **Credentials untracked from git.** The tracked `.env` carried a
  generated-looking database password and SMTP relay credentials:
  rotate both if reused.

### Added

- **Deployment Verification workflow**: shellcheck + actionlint; Trivy
  scans of all three pinned images; weekly `check-pin-freshness` (digest
  drift + SonarQube community-build lag + Traefik release lag); and a
  deploy-and-test job that boots the stack and requires
  `/api/system/status` to report `UP` through Traefik.

[Unreleased]: https://github.com/heyvaldemar/sonarqube-traefik-letsencrypt-docker-compose/compare/v1.9.32...HEAD
[1.9.32]: https://github.com/heyvaldemar/sonarqube-traefik-letsencrypt-docker-compose/compare/v1.9.31...v1.9.32
[1.9.31]: https://github.com/heyvaldemar/sonarqube-traefik-letsencrypt-docker-compose/compare/v1.9.30...v1.9.31
[1.9.30]: https://github.com/heyvaldemar/sonarqube-traefik-letsencrypt-docker-compose/compare/v1.9.29...v1.9.30
[1.9.29]: https://github.com/heyvaldemar/sonarqube-traefik-letsencrypt-docker-compose/compare/v1.9.28...v1.9.29
[1.9.28]: https://github.com/heyvaldemar/sonarqube-traefik-letsencrypt-docker-compose/compare/v1.9.27...v1.9.28
[1.9.27]: https://github.com/heyvaldemar/sonarqube-traefik-letsencrypt-docker-compose/compare/v1.9.26...v1.9.27
[1.9.26]: https://github.com/heyvaldemar/sonarqube-traefik-letsencrypt-docker-compose/compare/v1.9.25...v1.9.26
[1.9.25]: https://github.com/heyvaldemar/sonarqube-traefik-letsencrypt-docker-compose/compare/v1.9.24...v1.9.25
[1.9.24]: https://github.com/heyvaldemar/sonarqube-traefik-letsencrypt-docker-compose/compare/v1.9.23...v1.9.24
[1.9.23]: https://github.com/heyvaldemar/sonarqube-traefik-letsencrypt-docker-compose/compare/v1.9.22...v1.9.23
[1.9.22]: https://github.com/heyvaldemar/sonarqube-traefik-letsencrypt-docker-compose/compare/v1.9.21...v1.9.22
[1.9.21]: https://github.com/heyvaldemar/sonarqube-traefik-letsencrypt-docker-compose/compare/v1.9.20...v1.9.21
[1.9.20]: https://github.com/heyvaldemar/sonarqube-traefik-letsencrypt-docker-compose/compare/v1.9.19...v1.9.20
[1.9.19]: https://github.com/heyvaldemar/sonarqube-traefik-letsencrypt-docker-compose/compare/v1.9.18...v1.9.19
[1.9.18]: https://github.com/heyvaldemar/sonarqube-traefik-letsencrypt-docker-compose/compare/v1.9.17...v1.9.18
[1.9.17]: https://github.com/heyvaldemar/sonarqube-traefik-letsencrypt-docker-compose/compare/v1.9.16...v1.9.17
[1.9.16]: https://github.com/heyvaldemar/sonarqube-traefik-letsencrypt-docker-compose/compare/v1.9.15...v1.9.16
[1.9.15]: https://github.com/heyvaldemar/sonarqube-traefik-letsencrypt-docker-compose/compare/v1.9.14...v1.9.15
[1.9.14]: https://github.com/heyvaldemar/sonarqube-traefik-letsencrypt-docker-compose/compare/v1.9.13...v1.9.14
[1.9.13]: https://github.com/heyvaldemar/sonarqube-traefik-letsencrypt-docker-compose/compare/v1.9.12...v1.9.13
[1.9.12]: https://github.com/heyvaldemar/sonarqube-traefik-letsencrypt-docker-compose/compare/v1.9.11...v1.9.12
[1.9.11]: https://github.com/heyvaldemar/sonarqube-traefik-letsencrypt-docker-compose/compare/v1.9.10...v1.9.11
[1.9.10]: https://github.com/heyvaldemar/sonarqube-traefik-letsencrypt-docker-compose/compare/v1.9.9...v1.9.10
[1.9.9]: https://github.com/heyvaldemar/sonarqube-traefik-letsencrypt-docker-compose/compare/v1.9.8...v1.9.9
[1.9.8]: https://github.com/heyvaldemar/sonarqube-traefik-letsencrypt-docker-compose/compare/v1.9.7...v1.9.8
[1.9.7]: https://github.com/heyvaldemar/sonarqube-traefik-letsencrypt-docker-compose/compare/v1.9.6...v1.9.7
[1.9.6]: https://github.com/heyvaldemar/sonarqube-traefik-letsencrypt-docker-compose/compare/v1.9.5...v1.9.6
[1.9.5]: https://github.com/heyvaldemar/sonarqube-traefik-letsencrypt-docker-compose/compare/v1.9.4...v1.9.5
[1.9.4]: https://github.com/heyvaldemar/sonarqube-traefik-letsencrypt-docker-compose/compare/v1.9.3...v1.9.4
[1.9.3]: https://github.com/heyvaldemar/sonarqube-traefik-letsencrypt-docker-compose/compare/v1.9.2...v1.9.3
[1.9.2]: https://github.com/heyvaldemar/sonarqube-traefik-letsencrypt-docker-compose/compare/v1.9.1...v1.9.2
[1.9.1]: https://github.com/heyvaldemar/sonarqube-traefik-letsencrypt-docker-compose/compare/v1.9.0...v1.9.1
[1.9.0]: https://github.com/heyvaldemar/sonarqube-traefik-letsencrypt-docker-compose/compare/v1.8.6...v1.9.0
[1.8.4]: https://github.com/heyvaldemar/sonarqube-traefik-letsencrypt-docker-compose/compare/v1.8.3...v1.8.4
[1.8.3]: https://github.com/heyvaldemar/sonarqube-traefik-letsencrypt-docker-compose/compare/v1.8.2...v1.8.3
[1.8.2]: https://github.com/heyvaldemar/sonarqube-traefik-letsencrypt-docker-compose/compare/v1.8.1...v1.8.2
[1.8.1]: https://github.com/heyvaldemar/sonarqube-traefik-letsencrypt-docker-compose/compare/v1.8.0...v1.8.1
[1.8.0]: https://github.com/heyvaldemar/sonarqube-traefik-letsencrypt-docker-compose/compare/v1.7.0...v1.8.0
[1.7.0]: https://github.com/heyvaldemar/sonarqube-traefik-letsencrypt-docker-compose/compare/v1.6.0...v1.7.0
[1.6.0]: https://github.com/heyvaldemar/sonarqube-traefik-letsencrypt-docker-compose/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/heyvaldemar/sonarqube-traefik-letsencrypt-docker-compose/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/heyvaldemar/sonarqube-traefik-letsencrypt-docker-compose/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/heyvaldemar/sonarqube-traefik-letsencrypt-docker-compose/compare/v1.2.1...v1.3.0
[1.2.1]: https://github.com/heyvaldemar/sonarqube-traefik-letsencrypt-docker-compose/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/heyvaldemar/sonarqube-traefik-letsencrypt-docker-compose/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/heyvaldemar/sonarqube-traefik-letsencrypt-docker-compose/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/heyvaldemar/sonarqube-traefik-letsencrypt-docker-compose/releases/tag/v1.0.0
