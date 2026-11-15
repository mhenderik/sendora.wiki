How Sendora is configured: environment variables for the server, and the admin settings, which can also come from the environment or a Kubernetes ConfigMap.

## Server variables

| Variable | Meaning |
|---|---|
| `SENDORA_DB_KEY_FILE` | Path to the 32-byte database key (required) |
| `SENDORA_DB_INITIALIZE` | `true` only for the first start of a new database |
| `DATA_DIR`, `HOST`, `PORT` | Data folder, listen address and port (`./data`, `127.0.0.1`, `8080`) |
| `APP_URL` | Public URL used in links, sign-in callbacks, origin checks and secure cookies |
| `SENDORA_TRUSTED_PROXIES` | Proxy address ranges whose `X-Forwarded-For` is believed |
| `SENDORA_SETUP_CODE` | Fixed first-run setup code (otherwise generated and logged) |
| `JWT_SECRET` | Optional session-signing secret, at least 32 characters |
| `SENDORA_FORCE_LOCAL_LOGIN` | Recovery: re-enable local sign-in if an external provider fails |
| `SENDORA_DISABLE_IP_BANS` | Recovery: switch off address blocking |

## Admin settings as configuration

Every admin setting has a variable `SENDORA_<SETTING KEY IN CAPITALS>`, for example `SENDORA_SMTP_HOST`, `SENDORA_ALLOW_SELF_REGISTRATION`, `SENDORA_IDLE_LOGOUT_MINUTES`.

- The configuration **wins**: validated with the same rules as the screen, written at every start, read-only in Admin → Settings.
- An invalid value **stops the server** with a message naming the variable.
- Secrets use `_FILE`: `SENDORA_SMTP_PASSWORD_FILE=/run/secrets/smtp-password`.
- Login providers: `SENDORA_PROVIDER_<ID>_<FIELD>` (`TYPE`, `NAME`, `TENANT_ID`, `ISSUER_URL`, `CLIENT_ID`, `CLIENT_SECRET[_FILE]`, `ENABLED`, `ALLOW_REGISTRATION`, `TRUST_EMAIL`, `ICON`); callback `<APP_URL>/api/auth/oidc/config-<id>/callback`.

The complete list of all 50 settings with defaults: [docs/configuration.md](https://github.com/mhenderik/sendora/blob/main/docs/configuration.md#settings-from-a-configmap-or-environment-variables).

## Typical choices

- **Mail:** `SENDORA_SMTP_HOST`, `_PORT`, `_TLS`, `_USER`, `_PASSWORD_FILE`, `_FROM`, optional `_REPLY_TO`. With Gmail the From address must be a verified *Send mail as* alias.
- **Registration:** off by default (`SENDORA_ALLOW_SELF_REGISTRATION=false`); restrict with `SENDORA_REGISTRATION_EMAIL_DOMAINS`.
- **Two-step verification:** `SENDORA_MFA_POLICY=off|optional|admins|all`. Passkeys need HTTPS or localhost.
- **Languages:** import extra interface and mail languages under Admin → Languages and Admin → Email templates; ready-made files in [custom-translations](https://github.com/mhenderik/sendora/tree/main/custom-translations).
