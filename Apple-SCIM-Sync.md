# Apple SCIM Sync

## What it does

When enabled, SSF Transmitter syncs users from Authentik to Apple Business Manager (ABM) once per hour using the SCIM 2.0 protocol. This provisions Authentik users as managed Apple IDs in ABM.

**Why this matters for CAEP:** Apple only accepts CAEP security events for users who exist as managed Apple IDs in ABM. If a user hasn't been provisioned via SCIM first, Apple will reject events for that user with `400 invalid_request`.

SCIM sync and CAEP event delivery are independent — the service works without SCIM, but CAEP events will only succeed for users already in ABM.

## Required variables

| Variable | Description |
|---|---|
| `APPLE_SCIM_CLIENT_ID` | Client ID from ABM → Settings → Directory Sync |
| `APPLE_SCIM_CLIENT_SECRET` | Client secret from ABM. See note on expiry below. |
| `AUTHENTIK_URL` | Base URL of your Authentik instance (e.g. `https://idp.example.com`) — no trailing slash |
| `AUTHENTIK_TOKEN` | Authentik API token with read access to users |

Optional:

| Variable | Default | Description |
|---|---|---|
| `APPLE_SCIM_GROUP_ID` | — | Authentik group UUID. If set, only members of this group are synced. Leave unset to sync all active users. |
| `APPLE_SCIM_SYNC_INTERVAL` | `3600` | Seconds between syncs. |

## Setting up in Apple Business Manager

1. Go to **ABM → Settings → Directory Sync**
2. Click **Connect** or **Configure**
3. Copy the **Client ID** and generate a **Client Secret**
4. Set these as `APPLE_SCIM_CLIENT_ID` and `APPLE_SCIM_CLIENT_SECRET` in `stack.env`

**Client secret expiry:** Apple generates secrets that expire after 6, 9, or 12 months depending on your ABM settings. When it expires:
1. Go back to ABM → Settings → Directory Sync
2. Generate a new client secret
3. Update `APPLE_SCIM_CLIENT_SECRET` in `stack.env`
4. Restart the container

## Creating the Authentik API token

The `AUTHENTIK_TOKEN` should belong to a dedicated **service account**, not your personal admin account. If your admin account is ever disabled or deleted, the sync will stop.

1. In Authentik, create a service user: **Directory → Users → Create** (e.g. `ssf-service`, type: Service Account)
2. Grant it read access to users (the default service account permissions are sufficient)
3. Go to **Directory → Tokens → Create**
   - **Identifier:** `ssf-transmitter-scim`
   - **User:** the service account created above
   - **Intent:** `API`
   - **Expiring:** disabled
4. Copy the token value and set it as `AUTHENTIK_TOKEN` in `stack.env`

## Step 3: Authorize SCIM (OAuth)

After setting the env vars and restarting, you must complete a **one-time OAuth authorization** to connect the transmitter to Apple. Without this step, SCIM sync will not run.

1. Visit `https://<SSF_BASE_URL>/apple-scim/authorize` in your browser  
   *(e.g. `https://idp.example.com/shared-signals/apple-scim/authorize`)*
2. You will be redirected to Apple's login page
3. Sign in with your **Apple Business Manager administrator account**
4. Click **Allow** when asked to grant access
5. You will be redirected back to `/apple-scim/callback` — the connection is now established

The startup log will show the authorization status on every restart:

```
✅ Apple SCIM OAuth       authorized (token valid)
```

If authorization has not been done:
```
⚠️  Apple SCIM OAuth       not authorized — visit https://idp.example.com/shared-signals/apple-scim/authorize to connect
```

If the token expired (Apple client secret expired):
```
⚠️  Apple SCIM OAuth       token expired — visit https://idp.example.com/shared-signals/apple-scim/authorize to re-authorize
```

**Note:** The OAuth token is stored in the SQLite database (`/app/data/ssf.db`). A container restart does not require re-authorization — the token persists. Re-authorization is only needed if the Apple client secret is rotated or the database is wiped.

## Verifying connectivity

When SCIM is enabled, the startup preflight probes the Authentik API and logs the result:

```
✅ Apple SCIM             enabled (sync every 3600s)
✅ Authentik API          https://idp.example.com (connected, 42 users)
```

If the token is wrong:
```
❌ Authentik API          401 — check AUTHENTIK_TOKEN
```

If the URL is unreachable:
```
⚠️  Authentik API          unreachable — check AUTHENTIK_URL
```

## Alert webhook

Set `APPLE_SCIM_ALERT_WEBHOOK_URL` to receive a push notification when SCIM sync stops working — for example when the Apple client secret expires or when re-authorization is needed after a token invalidation.

```
APPLE_SCIM_ALERT_WEBHOOK_URL=https://ntfy.sh/your-topic
```

Works with any service that accepts an HTTP POST with a JSON body: **Ntfy**, **Slack incoming webhooks**, **n8n**, **Make**, **Uptime Kuma push**, etc.

### Alert payload

```json
{
  "event": "scim_client_secret_expired",
  "severity": "critical",
  "message": "Apple SCIM client_secret has expired — generate a new secret in Apple Business Manager, update APPLE_SCIM_CLIENT_SECRET and re-authorize",
  "authorize_url": "https://idp.example.com/shared-signals/apple-scim/authorize",
  "timestamp": "2026-05-31T10:00:00+00:00"
}
```

### Alert events

| `event` | `severity` | When |
|---|---|---|
| `scim_client_secret_expired` | `critical` | Apple returns `invalid_client`, `invalid_grant` or `unauthorized_client` on token refresh — the client secret has most likely expired |
| `scim_no_valid_token` | `error` | Sync loop has no valid token — token refresh failed or authorization was never completed |

### Rate limiting

Alerts are rate-limited to **one per event type per hour** so a broken sync loop does not flood the webhook. The cooldown starts only after the webhook server is successfully reached — transient network failures (DNS blip, timeout) do not consume the window and will retry on the next sync cycle.

### Preflight check

When `APPLE_SCIM_ALERT_WEBHOOK_URL` is set, the startup log shows:

```
✅ Apple SCIM alerts      webhook configured
```

If it is not set:

```
⚠️  Apple SCIM alerts      APPLE_SCIM_ALERT_WEBHOOK_URL not set — set it to receive alerts when re-authorization is needed
```

### What to do when you receive an alert

**`scim_client_secret_expired`:**
1. Go to **ABM → Settings → Directory Sync**
2. Generate a new client secret
3. Update `APPLE_SCIM_CLIENT_SECRET` in `stack.env`
4. Restart the container
5. Visit `/apple-scim/authorize` to re-authorize (sync starts automatically after this)

**`scim_no_valid_token`:**
1. Check `GET /apple-scim/status` — look at `token_valid` and `has_refresh_token`
2. If not authorized: visit `/apple-scim/authorize`
3. If token expired and refresh failed: rotate the client secret (see above)

## Sync response

`POST /apple-scim/sync` returns a JSON summary:

```json
{
  "status": "ok",
  "created": 0,
  "updated": 0,
  "unchanged": 8,
  "conflicts": 0,
  "errors": 0
}
```

| Field | Meaning |
|---|---|
| `created` | New users provisioned in Apple |
| `updated` | Existing users whose data changed |
| `unchanged` | Users already in sync, no action taken |
| `conflicts` | Users with `USERNAME_CONFLICT_WITH_EXISTING_APPLE_ID` — email already used as a personal Apple ID |
| `errors` | Network or API errors during sync |

When `conflicts > 0`, a warning is logged with a link to [ABM Activity Centre](https://business.apple.com/main/activity). Email addresses in the warning are masked per `SSF_LOG_PII` setting. The affected users must accept an invitation in ABM Activity Centre to convert their personal Apple ID to a Managed Apple Account.

## Sync behavior notes

- User updates are sent to Apple with **SCIM PATCH** (partial update), not full PUT replacement.
- On `409 Conflict` during create, the sync may recover by looking up an existing Apple user with the same `userName` (email). Recovery runs only when that Apple record has **no** `externalId` or the **same** `externalId` as the Authentik user — this prevents linking your Authentik user to someone else's managed Apple ID.
- When `APPLE_SCIM_GROUP_ID` is set, membership is read from Authentik's group API (`/api/v3/core/groups/{pk}/`).

## Limitations

- Syncs once per hour (or per `APPLE_SCIM_SYNC_INTERVAL`). New users in Authentik may take up to one interval to appear in ABM.
- Only syncs active, internal Authentik users (external/LDAP users may require additional configuration).
- The `APPLE_SCIM_GROUP_ID` filter applies to Authentik group membership, not ABM group membership.
- Deleting a user in Authentik does not immediately remove them from ABM — disable the account in Authentik first (`active=false` propagates on next sync), then delete.
- Display name (`name` field in Authentik) is split on the first space to derive `givenName`/`familyName`. CJK names without spaces will have the entire name in `givenName` and an empty `familyName`. This will be configurable in v1.x.
- Users without an email address in Authentik are skipped with an `ERROR` log. If you need to deactivate such a user in Apple, disable them in Authentik **before** removing their email — the deactivation sync requires a valid email to identify the record.
