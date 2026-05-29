# Deployment

## Prerequisites

- Docker (tested with Docker Engine 24+)
- An existing Authentik instance
- A reverse proxy with TLS termination (Nginx Proxy Manager recommended)
- A DNS hostname pointing to your server

## Filesystem layout (Synology NAS)

```text
/volume2/docker/authentik/
├── compose.yml          ← Authentik + SSF Transmitter
├── stack.env            ← All secrets and config (never commit this)
├── shared-signals/
│   ├── keys/            ← RSA signing key (private.pem, jwks.json)
│   └── data/            ← SQLite database (ssf.db)
```

The `keys/` and `data/` directories are created automatically on first start if they don't exist.

## Docker Compose service block

Add this service under `services:` in your existing Authentik compose file:

```yaml
  ssf-transmitter:
    image: ghcr.io/solarssk/ssf-transmitter:latest
    container_name: authentik-ssf
    restart: unless-stopped
    networks:
      - authentik_network
    env_file:
      - stack.env
    ports:
      - "127.0.0.1:${SSF_HOST_PORT:-62107}:${SSF_CONTAINER_PORT:-8000}"
    environment:
      SSF_ISSUER: "${SSF_ISSUER:?SSF issuer required}"
      SSF_BASE_URL: "${SSF_BASE_URL:?SSF base URL required}"
      SSF_ROOT_PATH: "${SSF_ROOT_PATH:-/shared-signals}"
      SSF_CONTAINER_PORT: "${SSF_CONTAINER_PORT:-8000}"
      SSF_WEBHOOK_AUTH_MODE: "${SSF_WEBHOOK_AUTH_MODE:-bearer}"
      SSF_WEBHOOK_TOKEN: "${SSF_WEBHOOK_TOKEN:?SSF webhook token required}"
      SSF_MANAGEMENT_TOKEN: "${SSF_MANAGEMENT_TOKEN:?SSF management token required}"
      LOG_LEVEL: "${LOG_LEVEL:-INFO}"
      TZ: Europe/Warsaw
    volumes:
      - /volume2/docker/authentik/shared-signals/keys:/app/keys
      - /volume2/docker/authentik/shared-signals/data:/app/data
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "5"
```

The `logging` section limits log storage to 50 MB (5 × 10 MB). Logs survive container crashes and restarts. To read them after a crash: `docker logs authentik-ssf`.

The existing network block stays unchanged:

```yaml
networks:
  authentik_network:
    name: authentik_network
    driver: bridge
    ipam:
      config:
        - subnet: 172.16.3.0/24
```

## Minimum required variables in `stack.env`

```env
SSF_ISSUER=https://idp.example.com/application/o/apple-id/
SSF_BASE_URL=https://idp.example.com/shared-signals
SSF_ROOT_PATH=/shared-signals
SSF_HOST_PORT=62107
SSF_CONTAINER_PORT=8000
SSF_MANAGEMENT_TOKEN=<openssl rand -hex 32>
SSF_WEBHOOK_AUTH_MODE=bearer
SSF_WEBHOOK_TOKEN=<openssl rand -hex 32>
```

See [Configuration](Configuration) for all variables.

## Nginx Proxy Manager

In the existing proxy host for your IdP hostname, add a custom location:

```nginx
location ^~ /shared-signals/ {
    proxy_pass http://127.0.0.1:62107/;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

If `SSF_HOST_PORT` is changed, update the port here too.

## Authentik webhook setup

### Step 1 — Webhook Header Mapping

In Authentik: **Directory → Property Mappings → Create → Webhook Mapping**

Name it `SSF Bearer Token`, set the expression:

```python
return {
    "Authorization": "Bearer <SSF_WEBHOOK_TOKEN>"
}
```

Replace `<SSF_WEBHOOK_TOKEN>` with the actual token value.

> **Important:** Use `SSF_WEBHOOK_TOKEN` here — **not** `SSF_MANAGEMENT_TOKEN`.
> They protect different endpoints. Keeping them separate limits blast radius if one is compromised.

### Step 2 — Generic Webhook notification transport

In Authentik: **Alerts → Notification Transports → Create**

- Type: **Generic Webhook**
- URL: `http://authentik-ssf:8000/webhook/authentik`
- Attach the Header Mapping from Step 1

If `SSF_CONTAINER_PORT` is changed, update the port in the URL.

### Step 3 — Notification Rule

In Authentik: **Alerts → Notification Rules → Create**

- Severity: **Alert**
- Send to transport: the webhook from Step 2

Bind three separate policies to this rule (create an **Event Matcher Policy** for each):

| Policy name | Action |
|---|---|
| `SSF - logout event` | `Logout` |
| `SSF - user write event` | `User Write` |
| `SSF - user delete event` | `Model Deleted` + Model: `User` |

## Docker image tags

| Tag | Updated on |
|---|---|
| `latest` | Stable release tags only (`vX.Y.Z`) |
| `0.2`, `0.2.3` | Semver tags |
| `beta` | Every push to the `beta` branch |
| `sha-abc1234` | Every build (unique per commit) |

## Updating the container

In Portainer: open the stack → **Redeploy** → enable **Re-pull image** → Deploy.

Or via CLI:

```bash
docker compose pull && docker compose up -d
```
