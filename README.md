# npm-sync

Keeps one or more **backup** [Nginx Proxy Manager](https://nginxproxymanager.com) instances identical to a **master**, so a backup can take over if the master goes down.

- **One-way.** The master is the source of truth. Changes on the master reach every backup, and changes made directly on a backup are overwritten.
- **Scheduled.** Runs every 12 hours by default, on startup, and on demand from the web UI or API.
- **Certificates come from the master.** Backups never contact Let's Encrypt and need no DNS provider tokens.

[How it works](HOW-IT-WORKS.md) explains what a sync does and why.

## What is synced

| | |
|---|---|
| Proxy hosts, redirection hosts, 404 hosts, streams | created, updated and deleted to match the master |
| Let's Encrypt certificates | copied, refreshed on renewal |
| Custom (uploaded) certificates | copied while the master runs NPM v2.16.0 or older |
| Access lists | copied; passwords must be in npm-sync's config ([below](#access-list-passwords)) |

## Requirements

- NPM **v2.9.9** or later, tested with **v2.16.0**. Use the **same image tag** on the master and all backups, and upgrade them together. Forks such as NPMplus are not supported.
- An NPM user for npm-sync on each instance, **without 2FA**.
- The same `TZ` on the master and all backups.
- A trusted network between npm-sync and the NPM admin ports, or `https://` URLs. Private keys pass through npm-sync when certificates are copied.

## Quick start

1. Copy [`config.example.yaml`](config.example.yaml) to `config.yaml` and fill in the URLs and credentials.
2. See what the first run would do, without changing anything:
   ```bash
   docker run --rm -v ./config.yaml:/config/config.yaml:ro \
     -e DRY_RUN=true -e CRON= ghcr.io/toyonix/npm-sync:latest
   ```
3. Run it:
   ```yaml
   services:
     npm-sync:
       image: ghcr.io/toyonix/npm-sync:latest
       restart: unless-stopped
       ports:
         - "8080:8080"
       volumes:
         - ./config.yaml:/config/config.yaml:ro
   ```
4. Open `http://<host>:8080`.

`latest` follows the `main` branch. Releases are also tagged `X.Y.Z` and `X.Y`.

## Configuration

Every setting and its default is in [`config.example.yaml`](config.example.yaml). Each one can also be set from the environment, which overrides the file. Any variable can instead be given as `<NAME>_FILE`, for Docker secrets.

```
MASTER_URL, MASTER_USERNAME, MASTER_PASSWORD
BACKUP1_URL, BACKUP1_USERNAME, BACKUP1_PASSWORD     # BACKUP2_..., no gaps
BACKUP1_FEATURES_STREAMS=false                       # per-backup overrides
BACKUP1_EXCLUDE_DOMAINS=backup-only.example.com
EXCLUDE_DOMAINS=internal.example.com,*.lab.example.com
CRON, RUN_ON_START, DRY_RUN, CONTINUE_ON_ERROR, ALLOW_EMPTY_MASTER, MAX_DELETES, HTTP_TIMEOUT
FEATURES_CERTIFICATES, FEATURES_PROXY_HOSTS, FEATURES_ACCESS_LISTS,
FEATURES_REDIRECTION_HOSTS, FEATURES_DEAD_HOSTS, FEATURES_STREAMS
WEB_PORT, WEB_USERNAME, WEB_PASSWORD, WEB_METRICS
LOG_LEVEL, LOG_FORMAT
ACCESSLIST<n>_NAME, ACCESSLIST<n>_USER<m>_USERNAME, ACCESSLIST<n>_USER<m>_PASSWORD
```

`npm-sync --print-config` shows the effective configuration with passwords masked.

### Access list passwords

NPM never returns access list passwords, so npm-sync needs the password of every user of every access list on the master:

```yaml
accessListPasswords:
  "Admin panels":       # access list name on the master
    alice: "s3cret"
```

If a password is missing or wrong, that list is not synced. Hosts that use it are **skipped** rather than exposed without protection, and they show as errors in the UI.

### Hosts that only exist on one side

Hosts matching `excludeDomains` are never synced and never touched on a backup:

```yaml
excludeDomains:
  - "internal.example.com"
  - "*.lab.example.com"      # subdomains, not lab.example.com itself
```

### Safety checks

npm-sync aborts a backup's run, without writing anything, if:

- the master has no objects of a type the backup has. A reset master would otherwise wipe the backup. If you deleted them on purpose, run once with `allowEmptyMaster: true`.
- the run would delete more than `maxDeletes` objects (default `10`). Raise the limit for one run, or check with `dryRun: true` first.

### One-shot mode

With `CRON=` and `WEB_PORT=0`, npm-sync runs once and exits with `0` on success or `1` on failure, for use with an external scheduler.

## Web UI, API and monitoring

The dashboard on port `8080` shows every instance, the last run, and what happened to each synced object. **Sync now** starts a run.

| | |
|---|---|
| `POST /api/v1/sync` | Start a run (`409` if one is already running) |
| `GET /api/v1/status` | Last run, per backup and per object (JSON) |
| `GET /api/v1/logs?level=info` | Recent log lines (JSON) |
| `GET /readyz` | `200` if the last run succeeded for every backup, else `503` |
| `GET /healthz` | `200` while the process is running |
| `GET /metrics` | Prometheus metrics, with `web.metrics: true` |

**Monitor `/readyz`.** It returns `503` when a backup couldn't be brought in line, so you find out before you need the backup.

Set `web.username` and `web.password` if anyone else can reach port 8080, because the UI and API can write to every backup.

## Limitations

- Custom certificates can't be newly copied from a master running NPM newer than v2.16.0. Existing copies keep working. Hosts without a copy are synced without TLS and shown as `degraded`. See [details](HOW-IT-WORKS.md#certificates).
- Certificate copies on backups are named `… [npm-sync:<id>]`. Don't rename them.

## Migrating from jeffersonraimon/npm-sync

The config moved from `/app/config.yml` to `/config/config.yaml`, and the image moved to `ghcr.io/toyonix/npm-sync`.

| Before | Now |
|---|---|
| `source` / `destinations` / `host` | `master` / `backups` / `url` |
| `interval_hours: 12` | `cron: "0 */12 * * *"` |
| `mirror` | always on; use `excludeDomains` for hosts to keep |
| `dry_run`, `log_level` | `dryRun`, `log.level` |

## Development

```bash
go test ./...               # unit tests against a fake NPM API
test/integration/run.sh     # two real NPM instances in Docker
```

## Credits and license

This project started as a fork of [npm-sync](https://github.com/jeffersonraimon/npm-sync) by Jefferson J. Raimon and was rewritten in Go. It is modelled on [adguardhome-sync](https://github.com/bakito/adguardhome-sync) by bakito.

MIT, see [LICENSE](LICENSE). The web UI embeds [Tabler](https://tabler.io)'s CSS (MIT, see [`THIRD_PARTY_LICENSES.txt`](internal/web/static/THIRD_PARTY_LICENSES.txt)).
