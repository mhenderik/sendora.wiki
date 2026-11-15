A map of the backend packages and the files that matter, one line each.

See also: [Architecture](Architecture) · [How to extend](How-To-Extend)

Repository: https://github.com/mhenderik/sendora — module `github.com/mhenderik/sendora` (`go.mod`).

## Top level

| Path | What |
|---|---|
| [`main.go`](https://github.com/mhenderik/sendora/blob/main/main.go) | Entry point: key file, store, `app.New`, jobs, HTTP server, graceful shutdown, import re-exec hand-off. Embeds `web/dist`. |
| `main_test.go` | Tests for the entry point. |
| `web/` | Vue 3 + Vite frontend; `web/dist` is embedded. Translation files in `web/src/i18n/`. |
| `docs/` | User documentation (configuration tables, security, email, ...). |
| `deploy/` | Docker Compose and Kubernetes examples. |
| `Dockerfile` | Builds SQLCipher 4.20.0, the frontend and the Go binary. |
| `custom-translations/` | Example UI language files for import. |

## `internal/app` — HTTP server and business logic

Package `app`: one `Server` type (`server.go`) with handler methods spread over files by topic.

| File | What lives there |
|---|---|
| `server.go` | `Server` struct, `New`, `Router` (all routes), `spa`, JSON helpers `jout`/`jerr`/`decode`, `ctxUser`, `bootstrap`, `lockStripe`, `emailBaseURL`. |
| `security.go` | `security` middleware, `routeClass` (rate-limit classes), `allowRequest`/`allowN` buckets, `sameOrigin`, `secureCookies`, `credentialVersion`, `canonicalEmail`. |
| `clientip.go` | Trusted proxies, `clientIP`, `requestHTTPS`. |
| `ipban.go` | Address blocking after repeated failures (`noteIPFailure`, `ipBlocked`), `ipBanKey` (/64 for IPv6), admin list/delete. |
| `auth.go` | `User`, `scanUser`, access/refresh tokens, `auth` and `admin` middleware, setup, login, refresh, logout, password reset, registration, email verification, profile, admin user CRUD. |
| `auth_policy.go` | `quotaChoice`, `recentSignIn`, `dummyHash`, `rejectLogin`, `onceUnlock`, `unlockLogin`. |
| `account_policy.go` | Account password policy settings and `requireAccountPassword`. |
| `local_login.go` | `local_login_enabled`, `SENDORA_FORCE_LOCAL_LOGIN`, lock-out guards for external-only admins. |
| `idle.go` | `idle_logout_minutes` and `idleExpired`. |
| `names.go` | `validUsername`, path and text validation (`validateNewPath`, `validateText`, `hasFormatRune`). |
| `mfa.go` | MFA policy, TOTP and recovery-code login and enrolment, `mfaToken`, `mfaFactorsChanged`, admin MFA reset. |
| `totp.go` | RFC 6238 TOTP (`totpMatch`, `totpURI`). |
| `mfa_webauthn.go` | WebAuthn HTTP wiring: challenge store `waCeremonies`, login and registration ceremonies, rename/remove keys. |
| `providers.go` | Sign-in providers CRUD, OAuth/OIDC start and callback, `resolveExternalUser` (account linking). |
| `entra.go` | Microsoft Entra tenant/issuer normalisation and claim checks (`oidcIdentity`). |
| `registration_domains.go`, `registration_available.go` | Allowed email domains for self-registration; whether registration is offered. |
| `welcome.go` | Welcome mail with a one-time "choose your password" link. |
| `uploads.go` | Resumable upload API: create, status, PATCH chunk, complete, abort; `uploadDir`, path validation. |
| `share_files.go` | Append files to an existing share (`completeAppend`), list/delete single files, `shareTotalProblem`. |
| `share_ids.go` | Readable share IDs (`generateShareID`) and `claimShareDir`. |
| `shares.go` | Share model, public read/unlock/download/preview, owner actions (expire, extend, edit, delete), `removeShareIf`. |
| `share_policy.go` | Share password policy; `parseStrictBool`, `parseStrictInt`. |
| `integrity.go` | Verified download snapshots (`prepareDownload`), ZIP creation, SHA-256 checks, download slots. |
| `transfer_deadlines.go` | Idle deadlines and minimum transfer speed for uploads and downloads. |
| `preview_log.go` | Throttle for preview entries in the event log. |
| `reverse.go` | Upload invitations ("reverse shares"): create, list, revoke, accept (guest sessions). |
| `mail.go` | SMTP sending, template validation/rendering, download-mail outbox worker, template API. |
| `mailguard.go` | Mail limits (`takeMail`), `queueMail` worker pool, download-mail throttle. |
| `mail_languages.go` | Email languages API, `templateKey`. |
| `mail_bundle.go` | Export/import of all email templates as one JSON bundle. |
| `ui_languages.go` | Runtime UI translations (import/export JSON, public dictionaries). |
| `config.go` | `SENDORA_*` environment / `_FILE` configuration loader and managed providers. |
| `settings_validation.go` | `validateGeneralSetting`, `boolSettings`, `intSettings`. |
| `admin.go` | Settings API and `normalizeSetting`, branding, backgrounds, themes, stats, backups. |
| `branding_background.go` | Built-in background setting. |
| `eventlog.go`, `eventlog_export.go` | Optional activity log, retention, export. |
| `db_import.go` | Database import (prepare, apply, maintenance mode, swap and re-exec). |
| `jobs.go` | `RunJobs`, `maintain`, `pruneBackups`. |
| `*_test.go` | Tests; many are named after the hardening round that added them (`review2_test.go`, `bugfix_test.go`). |

## `internal/store` — database

| File | What |
|---|---|
| `store.go` | `Store`, base `schema`, `openStore`, `initSchema`, `runMigrations` (order!), `defaults` settings, built-in themes, `seed`, `Setting*`/`SetSetting`. |
| `cipher.go` | `openCipherDB` (one connection), `ReadDatabaseKey`, `OpenEncrypted`, integrity checks, `ExportDatabase` (encrypted backup/migration), `databaseDigest`. |
| `migration.go` | `SnapshotPlaintext` (legacy plaintext rollback copy), `VerifyDatabase`. |
| `import.go` | `ImportDatabase`, `PrepareImported` — sanitising an uploaded database. |
| `import_swap.go` | `SwapImportedDatabase`, `OpenEncryptedRecovering` (marker-based recovery). |
| `sharepath.go` | `ValidLongID`, `ShareDir`, `SharePath` — path containment for share files. |
| `policy.go` | Quotas: `MigratePolicy`, `ResolveQuota`, `StorageUsageTx`, `UserStorageUsage`. |
| `integrity.go` | `migrateIntegrity` (SHA-256 columns). |
| `mfa.go` | `migrateMFA` (TOTP, recovery codes, WebAuthn tables) and offline `ResetUserMFA`. |
| `sessions.go`, `idle.go` | Refresh-token columns `session_started`, `issued_at`; table `refresh_spent`. |
| `reverse_open.go`, `share_append.go` | Columns for open invitation links and append uploads. |
| `username_case.go` | Case-insensitive unique index on usernames. |
| `ipban.go`, `pending_registration.go`, `managed_providers.go`, `replyto.go` | Small additive migrations. |
| `mail_defaults.go` | `MailEvents`, `MailLanguages`, default texts per language, `migrateMailLocalization` (also creates `download_mail_outbox`). |
| `mail_languages.go` | `mail_languages` table, `ValidMailCode`, `ValidMailLanguage`. |
| `ui_languages.go` | `ui_translations` table and accessors. |

## `internal/webauthnlite` — WebAuthn verifier

Dependency-free relying-party verifier (standard library only), used as a second factor.

| File | What |
|---|---|
| `errors.go` | Package doc and typed errors (`ErrBadChallenge`, `ErrCounterRegression`, ...). |
| `rp.go` | `RPFromAppURL` (RP ID and origin from the application URL), `NewChallenge`. |
| `options.go` | Browser option structs (`CreationOptions`, `RequestOptions`), base64url helpers. |
| `verify.go` | `VerifyRegistration`, `VerifyAssertion`, client data and authenticator data checks; attestation `none` and `packed` (trust chain not evaluated). |
| `cbor.go`, `cose.go` | Minimal CBOR decoder; COSE keys ES256, EdDSA, RS256. |
| `virtual/` | Software authenticator **for tests only**, with its own CBOR encoder. |

## `cmd/sendora-db` — offline tool

[`cmd/sendora-db/main.go`](https://github.com/mhenderik/sendora/blob/main/cmd/sendora-db/main.go): `keygen`, `migrate`, `backup`, `snapshot-plaintext`, `verify`, `mfa-reset`. Run with the application stopped. Details in [Data model and migrations](Data-Model-and-Migrations#the-offline-tool-sendora-db).

## `third_party/go-sqlite3` — SQLCipher driver fork

Fork of `mattn/go-sqlite3` v1.14.53 wired in by `replace` in `go.mod`. Read `SENDORA_PATCH.md` before touching it.

| File | What |
|---|---|
| `SENDORA_PATCH.md` | What was changed and how to rebase. |
| `sqlcipher_link.go` | `#cgo pkg-config: sqlcipher`; bundled amalgamation disabled. |
| `sqlcipher_forbid_system.go` | Compile error with the `libsqlite3` build tag. |
| `sqlite3.go` | `SQLiteDriver.CipherKey`; key installed with `sqlite3_key` on open. |
| `upgrade/` | Upstream upgrade helper scripts. |
