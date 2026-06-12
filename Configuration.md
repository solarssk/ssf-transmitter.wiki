# Configuration

All configuration is done through environment variables. Copy `.env.example` to `stack.env` and edit.

## Required

| Variable | Description |
|---|---|
| `SSF_ISSUER` | Public base URL of this SSF transmitter used as the `iss` claim in all signed JWTs. **Recommended:** set to the same value as `SSF_BASE_URL`. If set to an Authentik OIDC application URL a startup warning is logged. Example: `https://idp.example.com/shared-signals` |
| `SSF_BASE_URL` | Public base URL where this service is reachable by SSF receivers. Example: `https://idp.example.com/shared-signals` |
| `SSF_MANAGEMENT_TOKEN` | Bearer token protecting all `/ssf/*` management endpoints. Minimum 32 characters. Generate with `openssl rand -hex 32`. |

## Webhook authentication

| Variable | Default | Description |
|---|---|---|
| `SSF_WEBHOOK_AUTH_MODE` | `bearer` | Authentication mode for the Authentik webhook. See modes below. |
| `SSF_WEBHOOK_TOKEN` | — | Required in `bearer` mode. Token Authentik sends as `Authorization: Bearer <token>`. Minimum 32 characters. |
| `SSF_WEBHOOK_SECRET` | — | Required in `hmac` mode. Secret used to verify `X-Authentik-Signature`. |

### Webhook auth modes

**`bearer`** (recommended) — Authentik sends `Authorization: Bearer <SSF_WEBHOOK_TOKEN>` via a Webhook Header Mapping property mapping. Requires `SSF_WEBHOOK_TOKEN`.

**`hmac`** (legacy) — Authentik signs each request with HMAC-SHA256 and sends `X-Authentik-Signature: sha256=<hmac>`. Requires `SSF_WEBHOOK_SECRET`.

**`unsigned`** (development only) — No authentication. Logs a loud warning on every request. Do not use in production.

> **Why two separate tokens?**
> `SSF_MANAGEMENT_TOKEN` guards the stream management API (`/ssf/*`) used by receivers.
> `SSF_WEBHOOK_TOKEN` guards the Authentik webhook (`/webhook/authentik`) used by Authentik.
> Keeping them separate limits blast radius: if the webhook token is ever leaked, the receiver-facing management API remains protected.

## Optional

| Variable | Default | Description |
|---|---|---|
| `SSF_ROOT_PATH` | `` (empty) | URL path prefix when running behind a reverse proxy sub-path. Example: `/shared-signals` |
| `SSF_HOST_PORT` | `62107` | Host port exposed by Docker. |
| `SSF_CONTAINER_PORT` | `8000` | Port the container listens on internally. |
| `SSF_DATABASE_PATH` | `/app/data/ssf.db` | Path to the SQLite database file inside the container. |
| `SSF_KEYS_DIR` | `/app/keys` | Directory where `private.pem` and `jwks.json` are stored. |
| `SSF_ALLOW_CUSTOM_ISSUER` | `false` | Set `true` to suppress the startup warning when `SSF_ISSUER` differs from `SSF_BASE_URL`. Useful during migration from older deployments. |
| `SSF_ENABLE_OPENAPI` | `false` | Set `true` to expose `/docs`, `/redoc`, and `/openapi.json`. Keep `false` on production deployments reachable from untrusted networks. |

`APP_VERSION` is set automatically in published Docker images (shown on `GET /` and in the startup banner). Locally it defaults to `dev`.

## Apple SCIM sync (optional)

When all four required fields are set the service syncs users from Authentik to Apple Business Manager once per hour. Leave unset to disable SCIM entirely — SSF/CAEP features work independently.

| Variable | Description |
|---|---|
| `APPLE_SCIM_CLIENT_ID` | Client ID from ABM → Settings → Directory Sync |
| `APPLE_SCIM_CLIENT_SECRET` | Client secret from ABM. Expires every 6/9/12 months — regenerate in ABM and update here. |
| `AUTHENTIK_URL` | Base URL of your Authentik instance. Example: `https://idp.example.com` |
| `AUTHENTIK_TOKEN` | Authentik API token with read access to users. Create in Authentik: Admin → Directory → Tokens → Create (type: API). Use a dedicated service account, not your personal admin account. |
| `APPLE_SCIM_GROUP_ID` | (Optional) Authentik group UUID. If set, only members of this group are synced. Leave unset to sync all active users. |
| `APPLE_SCIM_SYNC_INTERVAL` | (Optional) Seconds between syncs. Default: `3600` (1 hour). |
| `APPLE_SCIM_ALERT_WEBHOOK_URL` | (Optional) HTTPS URL to POST a JSON alert when re-authorization is needed or the client secret has expired. Works with Ntfy, Slack, n8n, Make, Uptime Kuma push, etc. See [Apple SCIM Sync — Alert webhook](Apple-SCIM-Sync#alert-webhook) for details. |

## Logging and security

| Variable | Default | Description |
|---|---|---|
| `LOG_LEVEL` | `INFO` | Log verbosity: `DEBUG`, `INFO`, `WARNING`, `ERROR`. Set `DEBUG` to log decoded SET JWT claims (PII fields redacted) and SCIM field-level diffs. Docker healthcheck hits are suppressed at all log levels. |
| `SSF_LOG_COLOR` | `false` | Set `true` to enable ANSI-coloured log output. Portainer renders ANSI codes — useful for quick visual triage. Requires the `colorlog` package (included in the image). Falls back to plain text if unavailable. |
| `SSF_LOG_PII` | `false` | When `false`, email addresses in logs are replaced by `[pii:<sha256[:8]>]`. Set `true` only in controlled debug environments. |
| `SSF_PII_PEPPER` | — | Secret key for the email pseudonymisation HMAC. Falls back to `SSF_MANAGEMENT_TOKEN` if unset — startup logs a `⚠️` warning when this happens. Set a dedicated value to keep PII pseudonymisation independent of the management credential. Generate with `openssl rand -hex 32`. |
| `SSF_FORWARDED_ALLOW_IPS` | `*` | Comma-separated IPs/CIDRs trusted for `X-Forwarded-For` headers (passed to Uvicorn `--forwarded-allow-ips`). Defaults to `*` for Docker network compatibility. Restrict to your reverse proxy subnet for hardened deployments, e.g. `172.18.0.0/16` for Nginx Proxy Manager on a Docker bridge. |
| `SSF_ALLOW_UNSIGNED_WEBHOOK` | `false` | **Deprecated** — use `SSF_WEBHOOK_AUTH_MODE=unsigned` instead. Kept for backward compatibility; logs a startup warning. Will be removed in a future release. |

## Startup preflight

On every container start, the service logs a ✅/⚠️/❌ line for each item before accepting requests:

```
── SSF Transmitter preflight  v0.3.0 ──
  ✅ SSF_ISSUER            https://idp.example.com/shared-signals
  ✅ SSF_BASE_URL           https://idp.example.com/shared-signals
  ✅ SSF_MANAGEMENT_TOKEN   configured (48 chars)
  ✅ SSF_WEBHOOK_AUTH_MODE  bearer
  ✅ SSF_WEBHOOK_TOKEN      configured (36 chars)
  ✅ Signing key            /app/keys/private.pem (exists)
  ✅ JWKS                   /app/keys/jwks.json (exists)
  ✅ Database               /app/data/ssf.db (exists)
  ⚠️  Apple SCIM             disabled — missing: APPLE_SCIM_CLIENT_ID, APPLE_SCIM_CLIENT_SECRET
── preflight OK — starting ──
```

Common ⚠️ warnings that don't stop the service:

- `SSF_ISSUER differs from SSF_BASE_URL` — set `SSF_ALLOW_CUSTOM_ISSUER=true` to suppress during migration, or align the values
- `SSF_ISSUER looks like an Authentik OIDC application URL` — `SSF_ISSUER` should be the transmitter's public URL, not the Authentik OIDC issuer
- `SSF_ALLOW_UNSIGNED_WEBHOOK DEPRECATED` — migrate to `SSF_WEBHOOK_AUTH_MODE=unsigned`

If any ❌ check fails, the container exits with code **0**. Docker's `restart: unless-stopped` will **not** restart it automatically — this is intentional. Fix the configuration error and start the container manually.

## Health check

The image includes a built-in `HEALTHCHECK` polling `GET /jwks.json` every 30 seconds. Portainer shows **(healthy)**/**(unhealthy)** next to the container. No `curl` or `wget` needed — uses Python stdlib.

If you need `depends_on: condition: service_healthy` in Compose:

```yaml
healthcheck:
  test: ["CMD-SHELL", "python3 -c \"import urllib.request,os; urllib.request.urlopen('http://localhost:' + os.getenv('SSF_CONTAINER_PORT','8000') + '/jwks.json', timeout=4)\""]
  interval: 30s
  timeout: 5s
  start_period: 15s
  retries: 3
```
