# API Reference

All endpoints are served under `SSF_BASE_URL` (e.g. `https://idp.example.com/shared-signals`).
The service is deployed behind a reverse proxy that handles TLS. All management endpoints require `Authorization: Bearer <SSF_MANAGEMENT_TOKEN>`.

> Canonical source: [`docs/API.md`](https://github.com/solarssk/ssf-transmitter/blob/main/docs/API.md) in the repository — update both when adding endpoints.

---

## Discovery

### `GET /`

Minimal public service discovery. No authentication.

JSON (default unless the client prefers HTML):

```json
{
  "service": "SSF Transmitter",
  "version": "0.5.7",
  "discovery": "/.well-known/ssf-configuration"
}
```

Unknown paths return `404` with a hint to `/.well-known/ssf-configuration` (JSON or HTML via `Accept`).

`GET /docs`, `/redoc`, and `/openapi.json` are disabled unless `SSF_ENABLE_OPENAPI=true` — see [Configuration](Configuration).

---

### `GET /.well-known/ssf-configuration`

Returns the SSF transmitter metadata document. Used by receivers to auto-configure the stream endpoint and JWKS URI.

**Response**
```json
{
  "issuer": "https://idp.example.com/shared-signals",
  "jwks_uri": "https://idp.example.com/shared-signals/jwks.json",
  "delivery_methods_supported": [
    "urn:ietf:rfc:8935"
  ],
  "configuration_endpoint": "https://idp.example.com/shared-signals/ssf/streams",
  "add_subject_endpoint": "https://idp.example.com/shared-signals/ssf/streams/subjects:add",
  "remove_subject_endpoint": "https://idp.example.com/shared-signals/ssf/streams/subjects:remove",
  "status_endpoint": "https://idp.example.com/shared-signals/ssf/status",
  "verification_endpoint": "https://idp.example.com/shared-signals/ssf/verification",
  "critical_subject_members": [],
  "spec_version": "1_0"
}
```

---

### `GET /jwks.json`

Returns the public JWKS used to verify RS256-signed SET JWTs issued by this service.

**Response**
```json
{
  "keys": [
    {
      "kty": "RSA",
      "use": "sig",
      "kid": "a1b2c3d4",
      "alg": "RS256",
      "n": "...",
      "e": "AQAB"
    }
  ]
}
```

---

## Stream Management

The service supports one active stream at a time. Creating a new stream replaces any existing one.
All stream endpoints require `Authorization: Bearer <SSF_MANAGEMENT_TOKEN>`.

### `POST /ssf/streams`

Creates a stream. The receiver calls this endpoint to register its push delivery URL and token.

**Request body:**

| Field | Required | Notes |
|---|---|---|
| `delivery.endpoint_url` | Yes | URL where SETs will be pushed |
| `delivery.endpoint_url_token` | Yes | Bearer token included in SET push requests |
| `aud` | Yes | Audience value used in JWT `aud` claim |
| `events_requested` | No | List of event URIs the receiver wants. Only events in this list are pushed; empty list = no filter. Legacy `caep/account-*` URIs are accepted and canonicalized to `risc/event-type/*` automatically. |
| `stream_id` | No | Custom ID; auto-generated UUID if omitted |

```json
{
  "delivery": {
    "endpoint_url": "https://receiver.example.com/sets",
    "endpoint_url_token": "receiver-bearer-token"
  },
  "aud": "https://receiver.example.com",
  "events_requested": [
    "https://schemas.openid.net/secevent/caep/event-type/session-revoked"
  ]
}
```

**Response** `201 Created`
```json
{
  "stream_id": "550e8400-e29b-41d4-a716-446655440000",
  "aud": "https://receiver.example.com",
  "delivery": {
    "method": "urn:ietf:rfc:8935",
    "endpoint_url": "https://receiver.example.com/sets"
  },
  "events_requested": ["https://schemas.openid.net/secevent/caep/event-type/session-revoked"],
  "status": "enabled",
  "created_at": 1716800000
}
```

> `endpoint_url_token` is never returned in responses.

On creation, a verification SET is pushed to the endpoint. If delivery fails, the stream is deleted and `502 Bad Gateway` is returned.

---

### `GET /ssf/streams`

Returns the current stream configuration.

**Response** `200 OK` — same shape as POST response.
**Response** `404 Not Found` — no stream configured.

---

### `PATCH /ssf/streams`

Updates fields on the existing stream. Omitted fields retain current values.

**Response** `200 OK` — updated stream.
**Response** `404 Not Found` — no stream configured.

---

### `DELETE /ssf/streams`

Removes the current stream.

**Response** `204 No Content`

---

### `POST /ssf/streams/subjects:add`

Acknowledges subject registration. Logs the request and returns `{"status": "ok"}`.
The service does not filter events by subject — all Authentik events are forwarded to the active stream.

---

### `POST /ssf/streams/subjects:remove`

Acknowledges subject removal. Same behaviour as `subjects:add`.

---

### `GET /ssf/status`

Returns the current stream status.

**Response** `200 OK` (stream exists)
```json
{
  "status": "enabled",
  "stream_id": "550e8400-e29b-41d4-a716-446655440000",
  "aud": "https://receiver.example.com",
  "events_requested": []
}
```

**Response** `200 OK` (no stream)
```json
{
  "status": "disabled",
  "reason": "no_stream"
}
```

---

### `POST /ssf/verification`

Triggers a receiver-initiated verification SET. The transmitter pushes a verification SET to the current stream's endpoint so the receiver can confirm push delivery is working.

Requires `Authorization: Bearer <SSF_MANAGEMENT_TOKEN>`.

**Request body** (optional):
```json
{ "state": "opaque-correlation-token" }
```
If `state` is provided it is included in the verification SET so the receiver can correlate the response. Body may be omitted entirely.

**Responses:**
- `202 Accepted` — verification SET delivered
- `404 Not Found` — no stream configured
- `502 Bad Gateway` — receiver rejected the verification SET

---

## Webhook Receiver

### `POST /webhook/authentik`

Receives event notifications from Authentik. Called by Authentik, not by SSF receivers.

**Authentication:** Bearer token (`Authorization: Bearer <SSF_WEBHOOK_TOKEN>`) in bearer mode, or `X-Authentik-Signature: sha256=<hmac>` in hmac mode. See [Configuration](Configuration) for modes.

**Response** `200 OK`
```json
{ "status": "ok", "delivered": 1, "failed": 0 }
```

Possible `status` values when no SET is delivered:
- `"ignored"` with `"reason": "unmapped_event"` — event has no SSF mapping
- `"ignored"` with `"reason": "missing_email"` — event has no user email
- `"ignored"` with `"reason": "no_enabled_stream"` — no active stream to deliver to
