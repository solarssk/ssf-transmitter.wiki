# Security Notes

For the full threat model, trust boundaries, and vulnerability disclosure process see [SECURITY.md](https://github.com/solarssk/ssf-transmitter/blob/main/SECURITY.md) in the repository.

This page covers the operational security checklist for production deployments.

## Production requirements

| Requirement | Why |
|---|---|
| Run behind a TLS-terminating reverse proxy (Nginx, Caddy) | All traffic must be HTTPS; the container speaks plain HTTP internally |
| `SSF_MANAGEMENT_TOKEN` ≥ 32 random characters | Guards stream create/update/delete endpoints |
| `SSF_WEBHOOK_TOKEN` ≥ 32 random characters (bearer mode) | Authenticates Authentik webhook requests |
| `/webhook/authentik` reachable only from the Authentik container | The webhook is Bearer-protected but only Authentik should POST to it |
| `/ssf/streams` reachable only by authorised receivers | Management API is authenticated but defence-in-depth applies |
| Mount `/app/keys` and `/app/data` to root-owned host paths | Signing key and receiver tokens must not be readable by other containers |
| `SSF_ENABLE_OPENAPI=false` in production | Swagger UI and `/openapi.json` are off by default; enable only in dev or a trusted LAN |

## What this service does

- Signs and pushes Security Event Tokens (SETs) to registered receivers via HTTPS POST
- Authenticates Authentik webhook requests (Bearer token by default; HMAC-SHA256 in legacy mode)
- Validates receiver endpoint URLs against SSRF: blocks RFC 1918, loopback, link-local, and unresolvable hostnames
- Re-validates receiver endpoint DNS before every push (DNS rebinding protection)
- Masks email addresses in logs by default (`SSF_LOG_PII=false`)
- Enforces strict Pydantic validation on all management API inputs
- Limits webhook request body to 64 KiB

## What this service does not do

- Encrypt receiver tokens at rest — stored in plaintext SQLite; protect the data volume
- Provide rate limiting — delegate to the reverse proxy in front
- Rotate signing keys automatically
- Support multiple simultaneous streams (single-stream design)
- Provide an admin panel — all configuration is environment variables
