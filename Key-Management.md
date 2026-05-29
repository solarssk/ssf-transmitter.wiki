# Key Management

## How the key is generated

On first startup, if `private.pem` or `jwks.json` are missing from `SSF_KEYS_DIR`, the service generates a new **RS256 4096-bit RSA key pair** and writes two files:

```
/app/keys/
├── private.pem    ← RSA private key, chmod 0600
└── jwks.json      ← Public JWKS served at /jwks.json
```

The key is generated once and never regenerated automatically as long as both files exist.

## Backup

**Back up `private.pem` before it leaves the initial container start.**

If the key is lost:
- All previously issued SET JWTs become unverifiable by receivers (the `kid` in the JWT header won't match any key in JWKS)
- Receivers will reject events until you rotate the key and they re-fetch the new JWKS

Store the backup in a secrets manager or encrypted offline storage — never in plain text alongside the compose file.

## Volume mount

The `keys/` directory must be mounted as a Docker volume so the key survives container restarts and image updates:

```yaml
volumes:
  - /volume2/docker/authentik/shared-signals/keys:/app/keys
```

The host path (`/volume2/docker/authentik/shared-signals/keys`) must be **owned by root** and not readable by other containers. The container runs as UID 10001 (`appuser`) — Docker will handle permissions on the mount.

## Key rotation

1. Stop the container
2. Delete the keys directory contents: `rm /volume2/docker/authentik/shared-signals/keys/*`
3. Start the container — a new key pair is generated on startup
4. Notify receivers to re-fetch JWKS

For Apple Business Manager: after key rotation you may need to re-register the SSF stream because Apple caches your JWKS. Check Apple's Business Manager settings for any stream errors.

## File permissions

The private key is created with `chmod 0600` (readable only by the owning user). The container runs as a non-root user (UID 10001, `appuser`). This prevents other processes in the container from reading the key.

Verify on the host:

```bash
ls -la /volume2/docker/authentik/shared-signals/keys/
# -rw------- 1 root root ... private.pem
# -rw-r--r-- 1 root root ... jwks.json
```
