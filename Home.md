# SSF Transmitter — Documentation

**SSF Transmitter** bridges Authentik and security event receivers (primarily Apple Business Manager) using the [OpenID Shared Signals Framework](https://openid.net/specs/openid-sharedsignals-framework-1_0.html).

It currently emits CAEP events for:

- Authentik logout
- Password change

RISC lifecycle events (`account-disabled`, `account-enabled`, `account-purged`) are **not** currently emitted.

A **stream** is the receiver configuration stored in SQLite: receiver URL, receiver bearer token, requested events, and current status.

## Source of truth

The repository `docs/` directory is canonical. This wiki mirrors those files and should be synced from the repo when documentation changes:

- [Repository docs index](https://github.com/solarssk/ssf-transmitter/blob/main/docs/README.md)
- [README](https://github.com/solarssk/ssf-transmitter/blob/main/README.md)
- [SECURITY.md](https://github.com/solarssk/ssf-transmitter/blob/main/SECURITY.md)

## Pages

| Topic | Page |
|---|---|
| Deployment | [Deployment](Deployment) |
| Synology + Authentik | [Synology Authentik Compose](Synology-Authentik-Compose) |
| Configuration | [Configuration](Configuration) |
| Upgrading | [Upgrading](Upgrading) |
| Event mapping | [Event Mapping](Event-Mapping) |
| Key management | [Key Management](Key-Management) |
| Apple SCIM sync | [Apple SCIM Sync](Apple-SCIM-Sync) |
| Security checklist | [Security Notes](Security-Notes) |
| Troubleshooting | [Troubleshooting](Troubleshooting) |
| API reference | [API Reference](API-Reference) |

## Current release

See the latest repository release notes:

- [v0.5.10 — Stream recovery hardening](https://github.com/solarssk/ssf-transmitter/releases/tag/v0.5.10)
