# Troubleshooting

## `unauthorized` when pulling the image

**Cause:** The GHCR package visibility is private (separate setting from repository visibility).

**Fix:** Go to `https://github.com/users/solarssk/packages/container/ssf-transmitter/settings` and set visibility to **Public**. Or log in on the host:

```bash
docker login ghcr.io
# Username: your GitHub username
# Password: GitHub personal access token with read:packages scope
```

---

## Container exits immediately on startup

**Cause:** A required environment variable is missing or invalid.

**Fix:** Check the logs:

```bash
docker logs authentik-ssf
```

Look for lines starting with `❌` in the preflight output. The container exits with code 0 if any critical check fails — this is intentional (prevents Docker from restart-looping on a broken config).

---

## Portainer deploy fails with status 500

**Cause:** Missing or misnamed environment variable. The `:?` syntax in the compose file causes a hard failure for any unset required variable.

**Fix:** Ensure these are set in `stack.env`:
- `SSF_ISSUER`
- `SSF_BASE_URL`
- `SSF_MANAGEMENT_TOKEN`
- `SSF_WEBHOOK_TOKEN` (if `SSF_WEBHOOK_AUTH_MODE=bearer`)
- `SSF_WEBHOOK_SECRET` (if `SSF_WEBHOOK_AUTH_MODE=hmac`)

---

## Webhook returns 401 (bearer mode)

**Cause:** The `Authorization: Bearer <token>` header is missing or the token doesn't match `SSF_WEBHOOK_TOKEN`.

**Fix:** Verify that the Authentik Webhook Header Mapping expression returns:

```python
return {"Authorization": "Bearer <SSF_WEBHOOK_TOKEN>"}
```

and that this mapping is attached to the notification transport used by your SSF notification rule.

---

## Webhook returns 401 (hmac mode)

**Cause:** The `X-Authentik-Signature` header doesn't match.

**Fix:** Verify that `SSF_WEBHOOK_SECRET` in `stack.env` matches the HMAC secret configured in the Authentik Generic Webhook notification transport.

---

## Apple returns `400 invalid_request` / `Invalid security event token`

**Cause A — User not in Apple Business Manager:**
The most common cause. Apple rejects SETs for email addresses that don't exist as managed Apple IDs in your ABM organisation. CAEP events only work for users who have been provisioned into ABM first.

**Fix:** Set up [Apple SCIM Sync](Apple-SCIM-Sync) to provision Authentik users into ABM as managed Apple IDs. Test CAEP events only after users appear in ABM.

**Cause B — Malformed SET JWT:**
Apple may also reject the token if required JWT claims are missing or incorrect.

Expected SET payload shape:

```json
{
  "iss": "https://idp.example.com/application/o/apple-id/",
  "iat": 1716800000,
  "jti": "550e8400-e29b-41d4-a716-446655440000",
  "aud": ["https://federation.apple.com/feeds/business/caep/..."],
  "sub_id": {
    "format": "email",
    "email": "user@example.com"
  },
  "events": {
    "https://schemas.openid.net/secevent/caep/event-type/session-revoked": {}
  }
}
```

Required: `sub_id` at top level (SSF 1.0 §5.1), `typ: secevent+jwt` in JWT header, `kid` present, `aud` as single-element array, `exp` absent.

To inspect what is being sent, set `LOG_LEVEL=DEBUG` — the service logs all SET claims (PII fields redacted) before each push.

---

## Apple verification SET accepted (202) but event SET rejected (400)

**Cause:** The verification SET used to register the stream passed, but actual CAEP event SETs fail. This is almost always because the user's email doesn't match a managed Apple ID in ABM (see Cause A above).

The verification SET uses a `sub_id` with `format: opaque` (stream UUID), while event SETs use `format: email`. Apple only validates the subject email against their user directory for CAEP events, not for the verification step.

---

## Apple SCIM sync shows `updated=N unchanged=0` on every sync

**Cause:** Apple omits the `emails[].primary` flag from GET responses (RFC 7643 permits this). Older versions compared the primary email with `if e.get("primary")` which always returned `None` → email diff always `True` → unnecessary PUT every hour.

**Fix:** Upgrade to v0.5.3 or later — the `_primary_email()` helper falls back to the first email when no explicit `primary: true` is set.

### Apple rejects RISC SET with `invalid_request`

**Cause:** The event body inside `events` included a `subject` field. RISC lifecycle payloads must be `{}`; the user is identified only by the top-level `sub_id` claim.

**Fix:** Upgrade to v0.5.7 or later.

If you still see `updated=N` after upgrading, set `LOG_LEVEL=DEBUG` — the service now logs which specific field triggered the diff:
```
Apple SCIM: field diff for userName=user@example.com — {'email': True}
```

---

## Apple SCIM sync shows `conflicts=N`

**Cause:** Some users have a personal Apple ID using the same email address that you're trying to provision as a Managed Apple Account. Apple cannot automatically convert personal accounts.

**Fix:**
1. Go to **Apple Business Manager → Settings → Activity Centre**
2. Accept the pending invitations for the affected users
3. Each user will receive an email asking them to convert their account — they must accept it

Alternatively, the user can go to [appleid.apple.com](https://appleid.apple.com) and remove the `@yourdomain.com` email as a custom domain alias from their personal Apple ID.

---

## Preflight fails on startup

Read the ✅/⚠️/❌ lines in the container logs:

| Symbol | Meaning |
|---|---|
| ✅ | Check passed |
| ⚠️ | Warning — non-fatal, service starts but something may not work |
| ❌ | Error — service will exit after printing all checks |

Common ❌ causes:
- `SSF_MANAGEMENT_TOKEN too short` → token is less than 32 characters
- `Database dir not writable` → volume mount permissions issue; run `chown -R 10001:10001 /path/to/data`
- `SSF_WEBHOOK_TOKEN NOT SET` → required in bearer mode but not set in `stack.env`

Common ⚠️ causes:
- `Signing key not found — will be generated` → normal on first start
- `Apple SCIM disabled — missing: ...` → SCIM env vars not set; SSF/CAEP still works
- `SSF_ISSUER differs from SSF_BASE_URL` → set both to the same value (e.g. `https://idp.example.com/shared-signals`), or set `SSF_ALLOW_CUSTOM_ISSUER=true` to suppress during migration
- `SSF_ISSUER looks like an Authentik OIDC application URL` → `SSF_ISSUER` should be the transmitter's public URL, not `https://idp.example.com/application/o/...`
- `SSF_ALLOW_UNSIGNED_WEBHOOK DEPRECATED` → replace with `SSF_WEBHOOK_AUTH_MODE=unsigned` in `stack.env`
