How `SENDORA_*` environment variables and `_FILE` secrets become settings at startup, how they are validated with the same rules as the admin screen, and how to add a new setting end to end.

See also: [Data model: settings and groups](Data-Model-and-Migrations#settings-and-groups) · [How to extend](How-To-Extend#add-a-setting) · user table in [`docs/configuration.md`](https://github.com/mhenderik/sendora/blob/main/docs/configuration.md)

## Two kinds of configuration

| Kind | Read where | Examples |
|---|---|---|
| Runtime variables (process level, not settings) | `main.go`, `server.go` → `New`, `integrity.go`, `ipban.go` | `HOST`, `PORT`, `DATA_DIR`, `APP_URL`, `JWT_SECRET`, `SENDORA_DB_KEY_FILE`, `SENDORA_DB_INITIALIZE`, `SENDORA_SETUP_CODE`, `SENDORA_TRUSTED_PROXIES`, `SENDORA_FORCE_LOCAL_LOGIN`, `SENDORA_DISABLE_IP_BANS`, `SENDORA_VERIFIED_DOWNLOAD_MAX_BYTES` |
| Settings (rows in `settings`) | `internal/app/config.go` → `applyConfig` | `SENDORA_SMTP_HOST`, `SENDORA_MFA_POLICY`, ... — one per admin setting |
| Sign-in providers | `config.go` → `applyProviderConfig` | `SENDORA_PROVIDER_<ID>_<FIELD>` |

## When it runs

`internal/app/server.go` → `New` calls `s.applyConfig()` right after the signing secret is set up, on **every** start. An error panics with `configuration: <VARIABLE>: <reason>` and the server does not start. The configuration always wins over values stored by the admin screen.

## Settings from the environment

[`internal/app/config.go`](https://github.com/mhenderik/sendora/blob/main/internal/app/config.go) → `applyConfig`:

1. Load all keys from `settings` whose group is not `secret` or `email_templates`, minus `configExcluded` (`jwt_secret`, `ui_logo`, `ui_favicon`). Only keys that exist in the DB can be configured — new keys must be seeded first (`store.defaults`).
2. For each key try the names `SENDORA_<KEY IN CAPITALS>` (`settingEnvName`) and then the aliases in `configAliases` (`smtp_pass` → also `SENDORA_SMTP_PASSWORD`). The first name that is set wins.
3. `readConfigValue(name)`: if `NAME_FILE` is set, read that file (max 64 KiB, trailing `\r\n` removed); otherwise `os.LookupEnv(NAME)`. **An empty but defined variable counts as set** and writes an empty value (which must then pass validation).
4. Unless the key is in `secretKeys` (`admin.go`: `smtp_pass`): trim spaces and lower-case `TRUE`/`False` to `true`/`false`.
5. `normalizeSetting(key, value)` — the same function the admin screen uses.
6. `UPDATE settings SET value=? WHERE key=?` and record the key in `s.managedSettings`.

Removing a variable makes the setting editable again with its last value (nothing is reset).

## Shared validation: `normalizeSetting`

`internal/app/admin.go` → `normalizeSetting(k, str) (string, error)` runs a chain of validators. Each returns `(owned bool, err error)`: `owned` means "this key is mine"; some normalise the value through a pointer.

| Order | Validator | File | Keys |
|---|---|---|---|
| 1 | `store.ParseQuotaBytes` | `internal/store/policy.go` | `default_storage_quota_bytes` |
| 2 | `validateShareSetting` | `share_policy.go` | `require_share_password`, `share_password_*`, `allow_preview` |
| 3 | `validateAccountSetting` | `account_policy.go` | `account_password_*` |
| 4 | `validateBackgroundSetting` | `branding_background.go` | `ui_builtin_background` |
| 5 | `validateGeneralSetting` | `settings_validation.go` | `boolSettings`, `intSettings` (ranges), `application_name`, `application_url` (normalised), `default_language`, `smtp_tls`, `smtp_host`, `smtp_user`, `smtp_from`, `ui_background` |
| 6 | `validateReplyToSetting` | `mail.go` | `smtp_reply_to` (normalised) |
| 7 | `validateIPBanSetting` | `ipban.go` | `ip_ban_enabled`, `ip_ban_allowlist` (normalised) |
| 8 | `validateIdleSetting` | `idle.go` | `idle_logout_minutes` |
| 9 | `validateMFASetting` | `mfa.go` | `mfa_policy`, `mfa_totp_enabled`, `mfa_webauthn_enabled` |
| 10 | `validateLogSetting` | `eventlog.go` | `logging_enabled`, `log_retention_hours` |
| 11 | `normalizeLocalLoginSetting` | `local_login.go` | `local_login_enabled` |
| 12 | `normalizeRegistrationDomains` | `registration_domains.go` | `registration_email_domains` |

Keys that no validator owns are stored as given (today only `smtp_pass`). Booleans must be exactly `true`/`false` after step 4; integers use `parseStrictInt` (digits only, inside the range).

Checks that are **not** in `normalizeSetting` and therefore only apply in the admin screen (`putSettings`): turning local login off needs a safe state (`localLoginSafe`); changing SMTP host/port/user/TLS needs the password again (`msgSMTPPasswordAgain`); enforcing MFA needs a factor for the acting admin (`msgMFAEnforceSelf`).

## Managed settings and the UI lock

* `isManagedSetting(key)` / `managedSettingList()` (`config.go`).
* `GET /api/settings` (`getSettings`) returns `managed_settings: [...]`; secret values are returned as `""` plus `<key>_set: true|false`.
* `PUT /api/settings` (`putSettings`): for a managed key, a value different from the stored one → 400 "`<key>` is managed by the server configuration and cannot be changed here"; the same value (or a blank secret) is silently skipped. The frontend sends the whole settings object back, which is why equal values must pass.
* `web/src/views/admin/SettingsView.vue` disables the input of every managed key (`m(key)`) and lists them.

## Managed providers

`applyProviderConfig`:

1. Scan `os.Environ()` for `SENDORA_PROVIDER_*`. The rest (without `_FILE`) must be `<ID>_<FIELD>` with `<ID>` matching `^[A-Z0-9]{1,32}$` and `<FIELD>` in `providerFields`: `CLIENT_SECRET`, `ALLOW_REGISTRATION`, `TRUST_EMAIL`, `ISSUER_URL`, `TENANT_ID`, `CLIENT_ID`, `ENABLED`, `NAME`, `TYPE`, `ICON`. Anything else → startup error.
2. Per ID (sorted): UUID `config-<id in lower case>` (stable callback `/api/auth/oidc/config-<id>/callback`); `NAME` defaults to the ID; booleans accept `true/1/yes` and `false/0/no` with defaults `ENABLED=true`, `ALLOW_REGISTRATION=false`, `TRUST_EMAIL=false`; every field supports `_FILE`.
3. `validProvider` (same as the admin screen; Entra normalisation forces `TRUST_EMAIL=false`).
4. Existing provider with linked accounts: type, client ID and issuer may not change → startup error ("use a new `<ID>`"). Empty `CLIENT_SECRET` keeps the stored secret.
5. Insert or update with `managed=1`.
6. Providers that were managed but are no longer configured get `managed=0` (kept, now editable).

The admin API refuses to update or delete managed providers (`providers.go` → `providerManaged`, `msgProviderManaged`, 409).

## Adding a new setting end to end

| Step | File | What to do |
|---|---|---|
| 1. Default | `internal/store/store.go` → `defaults` | Add `{"my_key", "<group>", "<default>"}`. `seed` inserts it with `INSERT OR IGNORE` on the next start; existing installs get the default. Pick the group deliberately (`system`, `ui`, `email`); `SetSetting` would otherwise create it as `system`. |
| 2. Validation | Existing `validate*Setting` or `boolSettings`/`intSettings` in `settings_validation.go`; or a new `validateXxxSetting(key, val) (owned bool, err error)` called from `normalizeSetting` | Fail closed; return an English message (it is shown to users — see translations below). |
| 3. Reading | Handler code | `s.St.Setting`, `SettingBool`, `SettingInt(key, def)` — or a typed helper that falls back to a safe value on corrupt data (pattern: `idleLogoutMinutes`, `mfaGlobal`). Never call it with a transaction or rows open. |
| 4. Public? | `server.go` → `bootstrap` | Only if the SPA needs it before login. |
| 5. Admin UI | `web/src/views/admin/SettingsView.vue` (or `Security.vue`, `Branding.vue`, ...) | Add the input with `:disabled="m('my_key')"`; wrap labels in `t('…')`/`tr('…')`, then run `node web/scripts/i18n-keys.mjs` and add the Dutch text to `web/src/i18n/nl.json`. |
| 6. Docs | wiki [Configuration](Configuration) and `docs/configuration.md` | Add a row `SENDORA_MY_KEY` / default / `my_key` to the settings table (and wherever the feature is described). |
| 7. Tests | `internal/app/config_test.go`, `admin_hardening_test.go` | Valid and invalid values via `PUT /api/settings` and via the environment; managed lock. |

The environment variable `SENDORA_MY_KEY` works automatically once the key is seeded — no change in `config.go` is needed. Do not pick a key whose variable name collides with a runtime variable (for example a key `trusted_proxies` would capture `SENDORA_TRUSTED_PROXIES`).

Secret settings: add the key to `secretKeys` (`admin.go`) so it is never returned, blank means "keep", and its value is not trimmed.
