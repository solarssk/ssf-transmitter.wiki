# SSF Transmitter — Documentation

**SSF Transmitter** bridges [Authentik](https://goauthentik.io) and security event receivers (primarily Apple Business Manager) using the [OpenID Shared Signals Framework](https://openid.net/specs/openid-sharedsignals-framework-1_0.html) (SSF) and [CAEP](https://openid.net/specs/openid-caep-1_0.html).

## What it does

When a user in Authentik logs out, changes their password, gets disabled, or is deleted, SSF Transmitter converts that event into a signed Security Event Token (SET) JWT and pushes it to registered receivers over HTTPS.

```
Authentik user event
        │
        ▼
  POST /webhook/authentik
        │
        ▼
  Event mapping (CAEP/RISC)
        │
        ▼
  RS256-signed SET JWT
        │
        ▼
  POST to receiver (e.g. Apple Business Manager)
```

**SSF** (Shared Signals Framework) is an OpenID standard for pushing security events between systems.
**CAEP** (Continuous Access Evaluation Profile) defines specific event types like session-revoked and credential-change.
**RISC** (Risk and Incident Sharing) defines events like account-disabled and account-purged.

## Pages

| Topic | Description |
|---|---|
| [Deployment](Deployment) | Installation on Synology, Docker Compose, Nginx, Authentik setup |
| [Configuration](Configuration) | All environment variables with descriptions |
| [Event Mapping](Event-Mapping) | Authentik events → SSF/CAEP/RISC event types |
| [Key Management](Key-Management) | RSA key generation, backup, and rotation |
| [Apple SCIM Sync](Apple-SCIM-Sync) | Optional user provisioning from Authentik to Apple Business Manager |
| [Security Notes](Security-Notes) | Production checklist and what this service does/does not do |
| [Troubleshooting](Troubleshooting) | Common errors and fixes |
| [API Reference](API-Reference) | All HTTP endpoints with request/response examples |

## Repository

Source code, issues, and releases: [github.com/solarssk/ssf-transmitter](https://github.com/solarssk/ssf-transmitter)
