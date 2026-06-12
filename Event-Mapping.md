# Event Mapping

## Authentik → SSF/CAEP/RISC

When Authentik sends a webhook, SSF Transmitter maps the action to one or more SSF event types and pushes a signed SET for each.

| Authentik event | Condition | SSF event type |
|---|---|---|
| `authentik.core.auth.logout` | — | [`caep/session-revoked`](https://schemas.openid.net/secevent/caep/event-type/session-revoked) |
| `authentik.core.user.write` | `changed_fields` contains `password` | [`caep/credential-change`](https://schemas.openid.net/secevent/caep/event-type/credential-change) |
| `authentik.core.user.write` | `is_active` set to `false` | [`risc/account-disabled`](https://schemas.openid.net/secevent/risc/event-type/account-disabled) |
| `authentik.core.user.write` | `is_active` set to `true` | [`risc/account-enabled`](https://schemas.openid.net/secevent/risc/event-type/account-enabled) |
| `authentik.core.user.delete` | — | [`risc/account-purged`](https://schemas.openid.net/secevent/risc/event-type/account-purged) |
| `authentik.core.auth.login_failed` | — | *(ignored)* |

A single `user.write` event can emit multiple SSF events simultaneously. For example, disabling a user while also changing their password generates both `account-disabled` and `credential-change` in the same push.

## Event type definitions

**CAEP** (Continuous Access Evaluation Profile) events signal changes to active sessions:
- `session-revoked` — the user's session should be terminated immediately
- `credential-change` — the user's credentials have changed; any tokens issued with the old credentials should be revoked

**RISC** (Risk and Incident Sharing) events signal changes to account state:
- `account-disabled` — the account has been suspended; access should be blocked
- `account-enabled` — the account has been re-activated
- `account-purged` — the account has been permanently deleted

## SET payload shape

Each delivered SET is an RS256 JWT (`typ: secevent+jwt`). The affected user is identified by the **top-level** `sub_id` claim:

```json
{
  "sub_id": { "format": "email", "email": "user@example.com" },
  "events": {
    "https://schemas.openid.net/secevent/risc/event-type/account-disabled": {}
  }
}
```

- **CAEP** events (`session-revoked`, `credential-change`) use an empty `{}` in `events`.
- **RISC** lifecycle events (`account-disabled`, `account-enabled`, `account-purged`) also use an empty `{}` — do not put a `subject` inside the event body; strict receivers (including Apple) reject that as schema-invalid.
- **Verification** SETs use `sub_id` with `format: opaque` (the stream UUID), not email.

## Unmapped events

Events with no mapping (e.g. `authentik.core.auth.login`) are logged as:

```
WARNING Unmapped Authentik event action=authentik.core.auth.login
```

and discarded. No SET is pushed.

Events with a mapping but missing a user email are logged as:

```
WARNING Ignoring event: no email address found action=...
```

## Adding new mappings

Mappings are defined in `app/events/mapper.py`. Each Authentik action maps to a list of SSF event URI strings. Open a PR to add new entries.
