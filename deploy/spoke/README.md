# Warmbly at Spoke Design Labs

Self-hosted Warmbly (upstream: warmbly/warmbly, Apache-2.0).

| What | Where |
|---|---|
| Dashboard | https://app.warmbly.spoke.design |
| API | https://api.warmbly.spoke.design |
| Admin | https://admin.warmbly.spoke.design |
| MCP (Claude Code) | https://api.warmbly.spoke.design/v1/mcp |
| Server | Hetzner CX23 `warmbly` (hel1), 37.27.19.138, Ubuntu 24.04 |
| DNS | Netlify DNS zone `spoke.design`: A `warmbly` + A `*.warmbly` -> server |
| Install dir | `/opt/warmbly` (`.env` holds secrets, 0600; back it up off-server) |
| Backups | `warmbly-backup.timer`, daily, keeps 14, into `/opt/warmbly-backups` |

## How it was installed

```sh
# on the server, as root, after verifying install.sh against install.sh.sha256
sh install.sh --yes --host warmbly.spoke.design --tls caddy --backup-dir /opt/warmbly-backups
```

Caddy (in the stack) terminates TLS for app/api/admin/ws/track/forms/portal subdomains.
UFW allows only 22, 80, 443.

## Installer v0.9.8 gaps (patched by hand in /opt/warmbly/.env)

The backend refused to start until these were appended:

```
GEODB_PATH=/app/data/GeoLite2-City.mmdb   # required variable; the file itself is optional
EMAIL_NAME=Warmbly
```

## Common operations

```sh
cd /opt/warmbly
docker compose ps
docker compose logs -f backend
docker compose exec backend warmblyctl status
docker compose exec backend warmblyctl setup-link   # only while unclaimed
```

## Connect Claude Code

```sh
claude mcp add --scope user --transport http warmbly https://api.warmbly.spoke.design/v1/mcp
```

Then authenticate via `/mcp` in Claude Code.
