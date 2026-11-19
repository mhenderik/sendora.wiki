The complete reference for configuring Sendora: server environment variables, every admin setting with its `SENDORA_` variable, secrets from files, login providers and deployment examples.

- [How configuration works](#how-configuration-works)
- [Server environment variables](#server-environment-variables)
- [Settings from the environment or a ConfigMap](#settings-from-the-environment-or-a-configmap)
- [Settings reference](#settings-reference)
  - [General](#general) · [Sharing](#sharing) · [Accounts and registration](#accounts-and-registration) · [Two-step verification](#two-step-verification) · [Security and address blocking](#security-and-address-blocking) · [Sessions and sign-in](#sessions-and-sign-in) · [Administrator protection](#administrator-protection) · [Mail (SMTP)](#smtp) · [Appearance](#appearance) · [Privacy and terms](#privacy-and-terms) · [Audit log](#audit-log) · [Backups and cleanup](#backups-and-cleanup) · [Legacy settings](#legacy-settings)
- [Secrets from files (`_FILE`)](#secrets-from-files-_file)
- [Login providers (`SENDORA_PROVIDER_<ID>_<FIELD>`)](#login-providers)
- [Examples: Docker, Compose, Kubernetes](#examples)
- [Not configurable through variables](#not-configurable-through-variables)

## How configuration works

Sendora has two kinds of configuration:

- **Server variables** (bind address, data directory, database key, public URL, proxies, recovery switches)
  - Where it lives: Process environment only
  - How to change it: Change the environment and restart
- **Admin settings** (SMTP, registration, sharing limits, policies, appearance, …)
  - Where it lives: The encrypted SQLite database
  - How to change it: **Admin → Settings** (and related admin screens), *or* a `SENDORA_<KEY>` variable, which then wins and makes the field read-only

Login providers can also be configured in either place (**Admin → Login providers** or `SENDORA_PROVIDER_<ID>_<FIELD>`). Email templates, logo, favicon, themes and uploaded backgrounds are only managed in the admin interface.

## Server environment variables

These are read once at startup. None of them is stored in the database.

- **`HOST`** (default `127.0.0.1` (Docker image: `0.0.0.0`)): HTTP bind address.
- **`PORT`** (default `8080`): HTTP port.
- **`DATA_DIR`** (default `./data` (Docker image: `/data`)): Root for the database (`sendora.db`), stored files and `backups/`. Sendora restricts the directory to mode `0700`, so it must be owned by the process user (UID 10001 in the image).
- **`SENDORA_DB_KEY_FILE`** (default **required**, no default): Path to a regular file containing **exactly 32 raw bytes**, the database encryption key. See [Database key file](#database-key-file). Also used as the default `--key-file` of the `sendora-db` tool.
- **`SENDORA_DB_INITIALIZE`** (default `false`): Only the exact value `true` allows creating a **new** encrypted database when none exists. Set it for the private first start only, then set it back to `false`. An existing plaintext database is never migrated automatically, and an existing, empty or unreadable database is never overwritten.
- **`APP_URL`** (default unset): Canonical public origin, for example `https://files.example.com` (no path). Used for links in emails, OAuth/OIDC callbacks, origin checks and secure-cookie decisions. Takes precedence over the `application_url` admin setting. A trailing `/` is removed. When it is a loopback address, `localhost`, `127.0.0.1` and `[::1]` on the same port are accepted as the same origin.
- **`JWT_SECRET`** (default generated and stored in the database): (`JWT_SECRET_FILE`: read it from a mounted file.) Optional override for the session-signing secret. Must be **at least 32 characters with at least 8 distinct ones**, otherwise Sendora refuses to start. Keep it stable and high-entropy; changing it signs everyone out. Since 0.1.5 access, second-step and share-unlock tokens are signed with separate keys derived from it (HKDF-SHA256). A value in the plain variable is logged as a warning (never the value); prefer `JWT_SECRET_FILE`.
- **`SENDORA_SETUP_CODE`** (default generated): Optional fixed one-time code for the first-run setup page, for automated deployments. Trimmed and converted to upper case. Must be **at least 16 characters** and not one repeated character or a sequential run; otherwise it is ignored, a random code is generated and a log line says so. Only used while no account exists. Without it, a new code is printed in the log at every start until setup is done. Failed setup attempts count towards the address ban and are limited to 10 per minute across all addresses.
- **`SENDORA_TRUSTED_PROXIES`** (default unset): IPs/CIDRs (separated by commas, spaces or newlines) of reverse proxies whose `X-Forwarded-For` / `X-Forwarded-Proto` headers are trusted, for example `10.0.0.0/8,127.0.0.1`. See [Reverse proxies](#reverse-proxies). An invalid entry stops the server.
- **`SENDORA_FORCE_LOCAL_LOGIN`** (default unset): Exact value `true` re-enables local username/password sign-in even when `local_login_enabled` is `false`, without changing the database. Recovery switch for a broken external provider; a warning is logged at startup. Remove it afterwards.
- **`SENDORA_DISABLE_IP_BANS`** (default unset): Exact value `true` switches address blocking off regardless of `ip_ban_enabled`. Recovery switch if an administrator blocked their own address; remove it afterwards.
- **`SENDORA_DISABLE_ADMIN_IP_ALLOWLIST`** (default unset): Exact value `true` switches off the [administrator network restriction](#administrator-protection) (`admin_ip_allowlist`) and allows saving a list that does not contain your own address. Recovery switch after locking yourself out; remove it afterwards.
- **`SENDORA_AUDIT_FORWARD_WEBHOOK_TOKEN_FILE`** (default unset): File with the bearer token for the audit-log webhook (optional). See [Audit log](Audit-Log#forwarding-off-the-host).
- **`SENDORA_METRICS_TOKEN_FILE`** (default unset): File with the bearer token for `GET /api/metrics` (Prometheus). Without it the endpoint answers 404.
- **`SENDORA_VERIFIED_DOWNLOAD_MAX_BYTES`** (default `17179869184` (16 GiB)): Maximum size in bytes of each temporary verified-download snapshot (one ZIP may need slightly more disk than the source files). Must be a positive integer; invalid or non-positive values silently fall back to the default.
- **`TZ`**: Container time zone.
  - Default: depends on the environment (Compose and the Kubernetes example set `UTC`)

**Secret files.** Since 0.1.5 every secret file (`JWT_SECRET_FILE`, the SMTP password file, provider client-secret files, the webhook and metrics token files) must be owned by root or the Sendora user and have **no group-write and no world access** (for example mode `0400` or `0440`), the same rule as the database key file. Otherwise Sendora refuses to start. At startup Sendora also warns about a non-loopback `HOST` without an `https` application URL, risky self-registration, and (once) `X-Forwarded-For` headers without `SENDORA_TRUSTED_PROXIES`.

> **Remote deployments:** set `APP_URL` to your canonical `https://` origin **before** sending email or configuring OAuth. Sendora never builds token-bearing links (password reset, welcome, share and invitation emails) or OAuth callbacks from the request `Host` or forwarded headers. Without a configured URL these only work on a loopback address (`localhost`, `127.0.0.1`), and plain `http://` is accepted only for loopback hosts.

### Database key file

`SENDORA_DB_KEY_FILE` must point to a file that:

1. is a **regular file** containing exactly **32 raw bytes** (not hex, not base64);
2. is owned by **root or the user Sendora runs as**;
3. has **no group-write and no "other" permissions** (group-read is allowed, so a Kubernetes Secret projected with mode `0440` and `fsGroup` works).

Never put the key value itself into an environment variable or command-line argument, and never store it inside `DATA_DIR`. See [Upgrades and Backups](Upgrades-and-Backups) for key handling during restore.

### Reverse proxies

- **Empty** `SENDORA_TRUSTED_PROXIES`: the TCP peer is the client; forwarded headers are ignored.
- **Configured**: the right-most `X-Forwarded-For` address that is not itself a trusted proxy is the client address used for rate limits, address blocking and download records, and `X-Forwarded-Proto: https` marks cookies `Secure` and enables HSTS.
- **Set this whenever Sendora runs behind an ingress or reverse proxy.** Otherwise every visitor appears to come from the proxy and all share one rate-limit budget (and one address block).

## Settings from the environment or a ConfigMap

Every setting of **Admin → Settings** (and the related settings on the Branding and Blocked addresses screens) can be set by the deployment. This suits Docker env files, Kubernetes ConfigMaps and GitOps.

**Naming.** The variable name is `SENDORA_` plus the setting key in capitals: `smtp_host` → `SENDORA_SMTP_HOST`, `allow_self_registration` → `SENDORA_ALLOW_SELF_REGISTRATION`. One alias exists: `SENDORA_SMTP_PASSWORD` for `smtp_pass`.

**Rules:**

1. **The configuration wins.** At every start each configured value is validated with exactly the same rules as the admin screen and written to the database.
2. **Read-only in the screen.** A configured setting is disabled in the admin interface, and the Settings page lists all managed settings at the top. To change it, change the variable and restart (in Kubernetes: edit the ConfigMap, then restart the pod).
3. **Invalid values stop the server** with a message naming the variable, so a wrong value never silently falls back to a default.
4. **Removing a variable** makes the setting editable again; it keeps its last value.
5. **Booleans** are `true` or `false` (case-insensitive). Other spellings such as `1` or `yes` are rejected for settings.
6. **Numbers** are whole numbers within the ranges listed below.
7. **Whitespace** around values is trimmed (except for the SMTP password).
8. **Secrets** (SMTP password, client secrets) belong in a Secret, not a ConfigMap. Use the [`_FILE` suffix](#secrets-from-files-_file).

> **Caveats**
> - Misspelled *setting* names (for example `SENDORA_SMTP_HOSTT`) are **ignored without a warning**, because any `SENDORA_*` name that is not a setting key is simply not read. Check the list of managed settings at the top of Admin → Settings after a deploy. (Misspelled *provider* variables do stop the server, see [Login providers](#login-providers).)
> - Some safety checks of the admin screen are interactive and do **not** run for configured values: turning `local_login_enabled` off without a working external administrator, or setting `mfa_policy` to `admins`/`all` before you have a second factor yourself, can lock you out. Use `SENDORA_FORCE_LOCAL_LOGIN=true` to recover from the first; for the second, set up two-step verification first or keep `mfa_policy` out of the configuration until you have.
> - When the SMTP host, port, user or security mode are changed in the screen, the stored SMTP password must be typed again. This protection does not apply to values from the configuration (the deployment is trusted).

## Settings reference

Columns: **Key** is the setting name (also used by the API), **Variable** is the environment name, **Default** is the value of a new installation, **Allowed values** is what validation accepts. "Bool" means `true` or `false`.

### General

- **`application_name`** (default `Sendora`): Name shown in the interface and available as `{{.ApplicationName}}` in email templates.
  - Variable: `SENDORA_APPLICATION_NAME`
  - Allowed values: 1–80 characters, no control characters
- **`application_url`** (default empty): Public URL ("Public URL" in the screen). Used for email links and origin checks when `APP_URL` is not set; `APP_URL` always takes precedence.
  - Variable: `SENDORA_APPLICATION_URL`
  - Allowed values: empty, or `http(s)://host[:port]` without path, query, fragment or credentials (trailing `/` removed)
- **`default_language`** (default `en`): Interface language for visitors who have not chosen one. See [Translations](Translations).
  - Variable: `SENDORA_DEFAULT_LANGUAGE`
  - Allowed values: a built-in interface language (`en`, `nl`, `de`, `fr`, `es`) or an imported custom interface language code
- **`show_language_selector`** (default `true`): Show the language menu in the header and on the sign-in page.
  - Variable: `SENDORA_SHOW_LANGUAGE_SELECTOR`
  - Allowed values: Bool

### Sharing

- **`default_expiry_time`** (default `7`): Expiry pre-selected for new shares, and used when an upload does not specify one.
  - Variable: `SENDORA_DEFAULT_EXPIRY_TIME`
  - Allowed values: 1–3650 (days)
- **`max_expiry_time`** (default `30`): Longest expiry a non-administrator may set, also when extending or changing a share's expiry. While a maximum is set, non-administrators cannot choose "never expires". Administrators are exempt when editing expiry.
  - Variable: `SENDORA_MAX_EXPIRY_TIME`
  - Allowed values: 0–3650 (days); `0` = no maximum
- **`max_share_size`** (default `2048`): Maximum total size of one share, including files added later. "MB" here means MiB (1024 × 1024 bytes). Separate from the storage quota; not a bandwidth limit.
  - Variable: `SENDORA_MAX_SHARE_SIZE`
  - Allowed values: 0–104857600 (MB); `0` = no limit
- **`default_storage_quota_bytes`** (default `10000000000` (10 GB)): Storage quota (stored plus reserved bytes) of every user who follows the default. The screen shows it in decimal GB. Personal quota overrides under Admin → Users are not changed. `0` means users on the default cannot store anything.
  - Variable: `SENDORA_DEFAULT_STORAGE_QUOTA_BYTES`
  - Allowed values: whole number of **bytes**, 0 to 9007199254740991 (digits only)
- **`allow_reverse_shares`** (default `true`): Allow upload invitations (email invitations and open upload links) so guests can upload files to users. When off, existing guest sessions cannot upload either.
  - Variable: `SENDORA_ALLOW_REVERSE_SHARES`
  - Allowed values: Bool
- **`allow_preview`** (default `true`): Allow in-browser preview of images, video and audio on share pages.
  - Variable: `SENDORA_ALLOW_PREVIEW`
  - Allowed values: Bool
- **`require_share_password`** (default `false`): Require a password on every new (non-guest) share.
  - Variable: `SENDORA_REQUIRE_SHARE_PASSWORD`
  - Allowed values: Bool
- **`share_password_min_length`** (default `8`): Minimum length of share passwords.
  - Variable: `SENDORA_SHARE_PASSWORD_MIN_LENGTH`
  - Allowed values: 1–72
- **`share_password_require_upper`** (default `false`): Share passwords need an uppercase letter.
  - Variable: `SENDORA_SHARE_PASSWORD_REQUIRE_UPPER`
  - Allowed values: Bool
- **`share_password_require_lower`** (default `false`): Share passwords need a lowercase letter.
  - Variable: `SENDORA_SHARE_PASSWORD_REQUIRE_LOWER`
  - Allowed values: Bool
- **`share_password_require_digit`** (default `false`): Share passwords need a digit.
  - Variable: `SENDORA_SHARE_PASSWORD_REQUIRE_DIGIT`
  - Allowed values: Bool
- **`share_password_require_symbol`** (default `false`): Share passwords need a symbol.
  - Variable: `SENDORA_SHARE_PASSWORD_REQUIRE_SYMBOL`
  - Allowed values: Bool

The share password policy applies to passwords set on new shares; existing shares keep their passwords. If the stored policy is ever corrupt, Sendora fails closed (requires a 72-character password). More in [Sharing and Transfers](Sharing-and-Transfers).

### Accounts and registration

- **`allow_self_registration`** (default `false`): Allow public sign-up. The "Create account" option only appears when this is on, local sign-in is enabled **and** SMTP is configured. Public sign-up always requires email verification. See [Email and Notifications](Email-and-Notifications#public-registration).
  - Variable: `SENDORA_ALLOW_SELF_REGISTRATION`
  - Allowed values: Bool
- **`registration_email_domains`** (default empty (any domain)): Only addresses in these **exact** domains may self-register (subdomains are not included). Stored one per line, lower case, duplicates removed. Does not affect accounts created by administrators or external providers.
  - Variable: `SENDORA_REGISTRATION_EMAIL_DOMAINS`
  - Allowed values: up to 50 domains separated by commas, spaces or newlines; plain lowercase hostnames with at least two labels (`example.com`), no `@`, wildcard, scheme or path; use punycode for international names
- **`account_password_min_length`** (default `8`): Minimum length of local account passwords. A stored value below 8 is raised to 8 at upgrade.
  - Variable: `SENDORA_ACCOUNT_PASSWORD_MIN_LENGTH`
  - Allowed values: 8–72
- **`account_password_max_age_days`**: Local passwords older than this must be changed. See [Password maximum age](Accounts-and-Authentication#password-maximum-age-and-history).
  - Variable: `SENDORA_ACCOUNT_PASSWORD_MAX_AGE_DAYS`
  - Default: `365` on a **new** installation, `0` on an installation upgraded with existing accounts
  - Allowed values: 0–365 (days); `0` = never
- **`account_password_history`** (default `5`): A new password must differ from the current one and from this many earlier ones.
  - Variable: `SENDORA_ACCOUNT_PASSWORD_HISTORY`
  - Allowed values: 0–24; `0` = no check
- **`password_breach_check_online`** (default `false`): Also check new account passwords against the Have I Been Pwned range API (only the first 5 hex characters of the SHA-1 hash leave the server).
  - Variable: `SENDORA_PASSWORD_BREACH_CHECK_ONLINE`
  - Allowed values: Bool
- **`account_password_require_upper`** (default `false`): Account passwords need an uppercase letter.
  - Variable: `SENDORA_ACCOUNT_PASSWORD_REQUIRE_UPPER`
  - Allowed values: Bool
- **`account_password_require_lower`** (default `false`): Account passwords need a lowercase letter.
  - Variable: `SENDORA_ACCOUNT_PASSWORD_REQUIRE_LOWER`
  - Allowed values: Bool
- **`account_password_require_digit`** (default `false`): Account passwords need a digit.
  - Variable: `SENDORA_ACCOUNT_PASSWORD_REQUIRE_DIGIT`
  - Allowed values: Bool
- **`account_password_require_symbol`** (default `false`): Account passwords need a symbol.
  - Variable: `SENDORA_ACCOUNT_PASSWORD_REQUIRE_SYMBOL`
  - Allowed values: Bool

The account password policy applies whenever a local password is set or changed (setup, registration, reset, profile, administrators). Existing passwords keep working until they are next changed (or expire). New account passwords are also screened against an embedded list of common passwords, the username, email and application name, and simple repetitions or sequences. In the screen these settings are under **Admin → Security → Account password policy**. Passwords are limited to 72 bytes (bcrypt). More in [Accounts and Authentication](Accounts-and-Authentication).

### Two-step verification

- **`mfa_policy`**: `off`: no two-step verification at all (no enrolment, no reminder). `optional`: everyone may set it up, nobody is forced. `admins`: required for administrators. `privileged`: required for administrators and auditors. `all`: required for everyone. Individual users can be set to *required* or *exempt* under Admin → Users. A corrupt stored value is treated as `all`.
  - Variable: `SENDORA_MFA_POLICY`
  - Default: `optional` (new installations; upgraded installations keep their stored value)
  - Allowed values: `off`, `optional`, `admins`, `privileged`, `all`
- **`mfa_reminder_days`** (default `1`): A dismissed "Two-step verification is not set up yet" reminder returns after this many days. Not shown with `off`, to provider accounts or to guests.
  - Variable: `SENDORA_MFA_REMINDER_DAYS`
  - Allowed values: 0–365 (days); `0` = at every sign-in
- **`mfa_totp_enabled`** (default `true`): Allow authenticator apps (TOTP).
  - Variable: `SENDORA_MFA_TOTP_ENABLED`
  - Allowed values: Bool
- **`mfa_webauthn_enabled`** (default `true`): Allow passkeys and security keys. Only effective with an `https` public URL (`APP_URL`/`application_url`) or on localhost.
  - Variable: `SENDORA_MFA_WEBAUTHN_ENABLED`
  - Allowed values: Bool

Two-step verification applies to local accounts; external providers use their own MFA. In the screen (**Admin → Security**), `admins`/`privileged`/`all` can only be chosen after you set up a factor for your own account.

### Security and address blocking

- **`ip_ban_enabled`** (default `true`): Block client addresses after repeated failed sign-in style requests (wrong password, wrong two-step code, wrong share password). Overridden by `SENDORA_DISABLE_IP_BANS=true`.
  - Variable: `SENDORA_IP_BAN_ENABLED`
  - Allowed values: Bool
- **`ip_ban_allowlist`** (default empty): Addresses that are never blocked ("Never block these addresses" on Admin → Blocked addresses). Stored one canonical entry per line.
  - Variable: `SENDORA_IP_BAN_ALLOWLIST`
  - Allowed values: at most 50 IPs or CIDR ranges, separated by commas, semicolons, spaces or newlines; at most 4096 characters

How blocking works (fixed values): 10 failures within 10 minutes block the address for 30 minutes; repeat offenders are blocked twice as long each time, up to 24 hours; strikes are forgotten after 24 hours without a new block. IPv6 clients are grouped by `/64`. Downloads of public shares, token refresh and existing sessions are not affected. Blocks survive restarts and can be lifted under Admin → Blocked addresses. Behind a proxy, set [`SENDORA_TRUSTED_PROXIES`](#reverse-proxies). See [Security Notes](Security-Notes).

### Sessions and sign-in

- **`idle_logout_minutes`** (default `60`): Sign users out after this much inactivity, with a warning one minute before. Running uploads and downloads count as activity. A corrupt stored value falls back to 60.
  - Variable: `SENDORA_IDLE_LOGOUT_MINUTES`
  - Allowed values: 0–10080 (minutes, one week); `0` = never
- **`provider_session_max_hours`** (default `24`): A session started through a sign-in provider (and every session of an account without a local password) must sign in at the provider again after this many hours, so an account disabled at the identity provider loses access here too.
  - Variable: `SENDORA_PROVIDER_SESSION_MAX_HOURS`
  - Allowed values: 1–720 (hours)
- **`notify_new_signin`** (default `true`): Email users when they sign in from a browser family and network not seen for the account in the last 30 days (only keyed hashes are stored).
  - Variable: `SENDORA_NOTIFY_NEW_SIGNIN`
  - Allowed values: Bool
- **`local_login_enabled`** (default `true`): Allow sign-in with a local username and password. Turn off to allow external providers only. In the screen this is only possible when you are linked to an enabled provider yourself. Recovery: `SENDORA_FORCE_LOCAL_LOGIN=true`. With local login off, public registration and welcome emails are unavailable.
  - Variable: `SENDORA_LOCAL_LOGIN_ENABLED`
  - Allowed values: Bool

### Administrator protection

- **`admin_stepup_minutes`** (default `5`): Critical administrator actions (deleting or erasing users, role changes, sign-in providers, security settings, backup download/delete/restore, MFA reset requests) need a sign-in or confirmation (second factor, otherwise password) not older than this.
  - Variable: `SENDORA_ADMIN_STEPUP_MINUTES`
  - Allowed values: 1–60 (minutes)
- **`admin_idle_logout_minutes`** (default `15`): Administrator sessions end after this much inactivity (the stricter of this and `idle_logout_minutes`).
  - Variable: `SENDORA_ADMIN_IDLE_LOGOUT_MINUTES`
  - Allowed values: 0–10080 (minutes); `0` = same as `idle_logout_minutes`
- **`admin_ip_allowlist`** (default empty (no restriction)): Limits the administration and audit pages to these client addresses. Refusals get `403` and an `access_denied` audit record. A list without your own current address cannot be saved. Recovery: `SENDORA_DISABLE_ADMIN_IP_ALLOWLIST=true`.
  - Variable: `SENDORA_ADMIN_IP_ALLOWLIST`
  - Allowed values: IP addresses and CIDR ranges, one per line, at most 4096 characters

More in [Accounts and Authentication](Accounts-and-Authentication#administrator-safeguards).

### SMTP

Mail (SMTP) settings. See [Email and Notifications](Email-and-Notifications#smtp-setup) for a step-by-step setup.

- **`smtp_host`** (default empty): SMTP server. Empty = outgoing mail disabled.
  - Variable: `SENDORA_SMTP_HOST`
  - Allowed values: hostname or IP, at most 253 characters, no spaces, `/`, `\` or `@`
- **`smtp_port`** (default `587`): SMTP port.
  - Variable: `SENDORA_SMTP_PORT`
  - Allowed values: 1–65535
- **`smtp_tls`** (default `starttls`): `starttls`: plain connection that must upgrade to TLS. `tls`: implicit TLS (typically port 465). `none`: unencrypted, only for an intentionally trusted mail transport. TLS 1.2 or newer, certificate verified against the host name.
  - Variable: `SENDORA_SMTP_TLS`
  - Allowed values: `starttls`, `tls`, `none`
- **`smtp_user`** (default empty): SMTP sign-in user. Empty = no authentication. Also used as the sender when `smtp_from` is empty.
  - Variable: `SENDORA_SMTP_USER`
  - Allowed values: at most 320 characters, no control characters
- **`smtp_pass`** (default empty): SMTP password. Never shown by the API. A blank value in the screen keeps the stored password.
  - Variable: `SENDORA_SMTP_PASS` or `SENDORA_SMTP_PASSWORD` (prefer `_FILE`)
  - Allowed values: any text
- **`smtp_from`** (default empty): Sender (`From`) of all mail.
  - Variable: `SENDORA_SMTP_FROM`
  - Allowed values: empty or one address, optionally with a name: `Sendora <files@example.com>`
- **`smtp_reply_to`** (default empty): Optional `Reply-To` added to every message.
  - Variable: `SENDORA_SMTP_REPLY_TO`
  - Allowed values: empty or one address, optionally with a name, at most 320 characters

### Appearance

- **`ui_builtin_background`** (default `koenigssee`): Built-in background image (Admin → Branding). `none` shows the plain theme colour. Uploaded background images always replace the built-in one.
  - Variable: `SENDORA_UI_BUILTIN_BACKGROUND`
  - Allowed values: `koenigssee` (Misty lake), `medicine-bow` (Mountain lake), `hakkoda` (Autumn reflection), `northern-lights`, `starry-fjord`, `forest-dawn` (Forest illustration), `none`

Logo, favicon, uploaded backgrounds and themes are managed in the admin interface only.

### Privacy and terms

- **`privacy_url`** (default empty): Privacy statement, linked in the footer, on the sign-in page and on public share pages.
  - Variable: `SENDORA_PRIVACY_URL`
  - Allowed values: empty or an `https://` address (max. 500 characters)
- **`terms_url`** (default empty): Terms of use, linked in the same places.
  - Variable: `SENDORA_TERMS_URL`
  - Allowed values: empty or an `https://` address
- **`terms_version`** (default empty): Version label of the terms. Changing it asks everyone to accept again.
  - Variable: `SENDORA_TERMS_VERSION`
  - Allowed values: at most 40 characters
- **`terms_acceptance_required`** (default `false`): Every signed-in account must accept the current terms version once (needs `terms_url` and `terms_version`). See [Compliance and privacy](Compliance-and-Privacy#privacy-and-terms).
  - Variable: `SENDORA_TERMS_ACCEPTANCE_REQUIRED`
  - Allowed values: Bool

### Audit log

The audit log is always on (since 0.1.5). These settings are under **Admin → Security → Logging**; details in [Audit log](Audit-Log).

- **`audit_retention_days`** (default `90`): Records older than this are purged. A stored value below 90 is raised to 90 at upgrade.
  - Variable: `SENDORA_AUDIT_RETENTION_DAYS`
  - Allowed values: 90–365 (days)
- **`audit_log_ip`** (default `false`): Store the client address in audit records; also decides whether the recipient address of a download is stored.
  - Variable: `SENDORA_AUDIT_LOG_IP`
  - Allowed values: Bool
- **`audit_forward_stdout`** (default `false`): Write every record as a JSON line to standard output.
  - Variable: `SENDORA_AUDIT_FORWARD_STDOUT`
  - Allowed values: Bool
- **`audit_forward_syslog`** (default empty (off)): Send records as RFC 5424 syslog over TCP.
  - Variable: `SENDORA_AUDIT_FORWARD_SYSLOG`
  - Allowed values: `host:port`
- **`audit_forward_syslog_tls`** (default `true`): Use TLS for syslog (certificate verified).
  - Variable: `SENDORA_AUDIT_FORWARD_SYSLOG_TLS`
  - Allowed values: Bool
- **`audit_forward_webhook_url`** (default empty (off)): POST records as JSON batches. Bearer token from `SENDORA_AUDIT_FORWARD_WEBHOOK_TOKEN_FILE`; never put credentials in the URL.
  - Variable: `SENDORA_AUDIT_FORWARD_WEBHOOK_URL`
  - Allowed values: `https://` URL (`http://` only for `localhost`)

### Backups and cleanup

- **`backups_enabled`** (default `true`): Create an encrypted database backup in `DATA_DIR/backups` once every 24 hours (checked every 10 minutes; the first one about 10 minutes after start).
  - Variable: `SENDORA_BACKUPS_ENABLED`
  - Allowed values: Bool
- **`backup_keep`** (default `7`): Number of automatic backups to keep; older ones are deleted. Pre-import backups and old plaintext backups are never pruned.
  - Variable: `SENDORA_BACKUP_KEEP`
  - Allowed values: 1–365
- **`auto_clean_files`** (default `true`): Delete the files of shares that are no longer active (expired or download limit reached).
  - Variable: `SENDORA_AUTO_CLEAN_FILES`
  - Allowed values: Bool
- **`clean_files_days`** (default `7`): How long after the expiry date (or the creation date, for shares without expiry) files of inactive shares are deleted. Until then an owner can still reactivate the share.
  - Variable: `SENDORA_CLEAN_FILES_DAYS`
  - Allowed values: 0–3650 (days)
- **`expiry_warning_days`** (default `2`): Email share owners this many days before a share expires (once per share; requires SMTP, an owner email address and a valid public URL).
  - Variable: `SENDORA_EXPIRY_WARNING_DAYS`
  - Allowed values: 0–365 (days); `0` = off

Backups and restore: [Upgrades and Backups](Upgrades-and-Backups).

### Legacy settings

These keys still exist, are validated and can be set, but **have no effect** in the current version. They are listed so that a managed configuration does not fail on them.

- **`logging_enabled`, `log_retention_hours`**: Settings of the old 24-hour activity log. **Ignored since 0.1.5**; the audit log is always on. Remove them from your configuration.
  - Variable: `SENDORA_LOGGING_ENABLED`, `SENDORA_LOG_RETENTION_HOURS`
- **`require_email_verification`** (default `true`): Public sign-up **always** requires email verification, whatever this says.
  - Variable: `SENDORA_REQUIRE_EMAIL_VERIFICATION`
  - Allowed values: Bool
- **`ui_default_background`** (default `true`): Replaced by `ui_builtin_background`. An old `false` was converted to `ui_builtin_background=none` once during upgrade.
  - Variable: `SENDORA_UI_DEFAULT_BACKGROUND`
  - Allowed values: Bool
- **`ui_background`** (default empty): Not used.
  - Variable: `SENDORA_UI_BACKGROUND`
  - Allowed values: at most 200 characters, no `/` or `\`
- **`ui_use_unsplash`** (default `false`): Not used by the interface.
  - Variable: `SENDORA_UI_USE_UNSPLASH`
  - Allowed values: Bool
- **`ui_slideshow_seconds`** (default `30`): Not used by the interface.
  - Variable: `SENDORA_UI_SLIDESHOW_SECONDS`
  - Allowed values: 5–3600

## Secrets from files (`_FILE`)

Every setting variable and every provider variable can be read from a file instead: add `_FILE` to the name and give the path.

```sh
SENDORA_SMTP_PASSWORD_FILE=/run/secrets/sendora-config/smtp-password
SENDORA_PROVIDER_ENTRA_CLIENT_SECRET_FILE=/run/secrets/sendora-config/entra-client-secret
```

- If both `NAME_FILE` and `NAME` are set, the file wins.
- The file content is used as-is, except that trailing newline characters (`\r`, `\n`) are removed.
- Files larger than 64 KiB, or files that cannot be read, stop the server with an error naming the variable.
- A plain variable (without `_FILE`) also works, but exposes the secret in the process environment. Prefer files mounted from a Kubernetes Secret or Docker/Compose secret.
- For the SMTP password, the names are checked in this order: `SENDORA_SMTP_PASS_FILE`, `SENDORA_SMTP_PASS`, `SENDORA_SMTP_PASSWORD_FILE`, `SENDORA_SMTP_PASSWORD`. The first one found is used.

This mechanism is for admin settings and providers. Of the server variables only `JWT_SECRET` has a file form (`JWT_SECRET_FILE`); the database key is always a file (`SENDORA_DB_KEY_FILE`), and the webhook and metrics tokens are only read from files. Every secret file must meet the [permission rule](#server-environment-variables) (owner root or the Sendora user, no group-write, no world access), or Sendora refuses to start.

## Login providers

Login providers can be configured with `SENDORA_PROVIDER_<ID>_<FIELD>` instead of Admin → Login providers.

- `<ID>` is 1–32 **capital letters and digits** (no underscores). It keeps the provider's identity and callback URL stable. The callback URL to register at the identity provider is
  `<APP_URL>/api/auth/oidc/config-<id>/callback` with `<id>` in lower case.
- Each field can also be given as `<FIELD>_FILE` (see [Secrets from files](#secrets-from-files-_file)).

- **`TYPE`**: `entra`, `oidc`, `google` or `github` (case-insensitive).
  - Required: yes
- **`NAME`**: Text on the sign-in button. Default: the ID in lower case.
  - Required: no
- **`CLIENT_ID`**: Application (client) ID.
  - Required: yes
- **`CLIENT_SECRET` / `CLIENT_SECRET_FILE`**: Client secret. Prefer the `_FILE` form. If left empty on a later start, the previously stored secret is kept.
  - Required: usually
- **`TENANT_ID`**: Microsoft Entra directory (tenant) ID.
  - Required: for `entra`
- **`ISSUER_URL`**: Issuer URL (`http`/`https` with a host).
  - Required: for `oidc`
- **`ENABLED`**: `true` (default) or `false`.
  - Required: no
- **`ALLOW_REGISTRATION`**: Create accounts at first sign-in: `false` (default) or `true`.
  - Required: no
- **`TRUST_EMAIL`**: Trust the provider's verified email address: `false` (default) or `true`. Never used for Entra.
  - Required: no
- **`ICON`**: Optional icon name.
  - Required: no

Provider booleans accept `true`/`false`, `1`/`0` and `yes`/`no`; an empty value means the default.

**Behaviour:**

- Configured providers are marked *Managed by configuration* under Admin → Login providers and cannot be edited or deleted there.
- **Unknown `SENDORA_PROVIDER_*` variables stop the server**, so typos in field names are caught.
- An incomplete or invalid provider (missing type, client ID, tenant or issuer) stops the server.
- The type, client ID or issuer of a provider that already has **linked accounts** cannot change: the server refuses to start. Use a new `<ID>` instead.
- Removing all variables of a provider makes it editable in the screen again (it is not deleted).

Example for Microsoft Entra ID:

```sh
SENDORA_PROVIDER_ENTRA_TYPE=entra
SENDORA_PROVIDER_ENTRA_NAME="Company login"
SENDORA_PROVIDER_ENTRA_TENANT_ID=00000000-0000-0000-0000-000000000000
SENDORA_PROVIDER_ENTRA_CLIENT_ID=00000000-0000-0000-0000-000000000000
SENDORA_PROVIDER_ENTRA_CLIENT_SECRET_FILE=/run/secrets/sendora-config/entra-client-secret
SENDORA_PROVIDER_ENTRA_ALLOW_REGISTRATION=true
# callback URL to register in Entra: <APP_URL>/api/auth/oidc/config-entra/callback
```

Generic OpenID Connect:

```sh
SENDORA_PROVIDER_SSO_TYPE=oidc
SENDORA_PROVIDER_SSO_NAME="Single sign-on"
SENDORA_PROVIDER_SSO_ISSUER_URL=https://id.example.com/realms/main
SENDORA_PROVIDER_SSO_CLIENT_ID=sendora
SENDORA_PROVIDER_SSO_CLIENT_SECRET_FILE=/run/secrets/sendora-config/sso-client-secret
# callback: <APP_URL>/api/auth/oidc/config-sso/callback
```

Provider details: [Accounts and Authentication](Accounts-and-Authentication).

## Examples

### Docker

```sh
docker run -d --name sendora --restart unless-stopped -p 127.0.0.1:8080:8080 \
  -v "$PWD/data:/data" \
  -v "$PWD/database.key:/run/secrets/database.key:ro" \
  -v "$PWD/smtp-password:/run/secrets/smtp-password:ro" \
  -e SENDORA_DB_KEY_FILE=/run/secrets/database.key \
  -e APP_URL=https://files.example.com \
  -e SENDORA_TRUSTED_PROXIES=192.0.2.10 \
  -e SENDORA_SMTP_HOST=smtp.example.com \
  -e SENDORA_SMTP_USER=sendora@example.com \
  -e SENDORA_SMTP_PASSWORD_FILE=/run/secrets/smtp-password \
  -e "SENDORA_SMTP_FROM=Sendora <sendora@example.com>" \
  -e SENDORA_IDLE_LOGOUT_MINUTES=30 \
  ghcr.io/mhenderik/sendora:0.1.5
```

For the very first start add `-e SENDORA_DB_INITIALIZE=true` once, then recreate the container without it. More in [Docker Deployment](Docker-Deployment).

### Docker Compose

`docker-compose.yml`:

```yaml
services:
  sendora:
    image: ghcr.io/mhenderik/sendora:0.1.5
    restart: unless-stopped
    ports:
      - "127.0.0.1:8080:8080"
    env_file: sendora.env
    environment:
      APP_URL: https://files.example.com
      SENDORA_DB_KEY_FILE: /run/secrets/sendora_db_key
      SENDORA_DB_INITIALIZE: "${SENDORA_DB_INITIALIZE:-false}"
      SENDORA_SMTP_PASSWORD_FILE: /run/secrets/smtp_password
      TZ: UTC
    volumes:
      - ./sendora-data:/data
    secrets:
      - sendora_db_key
      - smtp_password

secrets:
  sendora_db_key:
    file: ./secrets/database.key   # raw 32 bytes, owned by root or UID 10001, mode 0400/0440
  smtp_password:
    file: ./secrets/smtp-password
```

`sendora.env` (every line is optional; values here are read-only in Admin → Settings):

```sh
SENDORA_ALLOW_SELF_REGISTRATION=false
SENDORA_IDLE_LOGOUT_MINUTES=60
SENDORA_SMTP_HOST=smtp.example.com
SENDORA_SMTP_PORT=587
SENDORA_SMTP_TLS=starttls
SENDORA_SMTP_USER=sendora@example.com
SENDORA_SMTP_FROM=Sendora <sendora@example.com>
SENDORA_SMTP_REPLY_TO=support@example.com
```

Compose local-file secrets keep the host file's owner and mode on Linux; Compose cannot remap them. Give the key file root or UID 10001 ownership and mode `0400` (UID 10001) or `0440` (root, group 10001) on the host. A complete example is in [`deploy/compose/`](https://github.com/mhenderik/sendora/blob/main/deploy/compose/README.md). More in [Installation-Docker-Compose](Installation-Docker-Compose).

### Kubernetes ConfigMap and Secret

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: sendora-config
  namespace: sendora
data:
  SENDORA_ALLOW_SELF_REGISTRATION: "false"
  SENDORA_IDLE_LOGOUT_MINUTES: "60"
  SENDORA_SMTP_HOST: smtp.example.com
  SENDORA_SMTP_PORT: "587"
  SENDORA_SMTP_TLS: starttls
  SENDORA_SMTP_USER: sendora@example.com
  SENDORA_SMTP_FROM: Sendora <sendora@example.com>
  SENDORA_PROVIDER_ENTRA_TYPE: entra
  SENDORA_PROVIDER_ENTRA_NAME: Company login
  SENDORA_PROVIDER_ENTRA_TENANT_ID: 00000000-0000-0000-0000-000000000000
  SENDORA_PROVIDER_ENTRA_CLIENT_ID: 00000000-0000-0000-0000-000000000000
  SENDORA_PROVIDER_ENTRA_ALLOW_REGISTRATION: "true"
```

Create the Secrets from files (no secret values in YAML):

```sh
kubectl -n sendora create secret generic sendora-db-key --from-file=database.key=./database.key
kubectl -n sendora create secret generic sendora-secrets \
  --from-file=smtp-password=./smtp-password \
  --from-file=entra-client-secret=./entra-secret
```

The relevant parts of the Deployment:

```yaml
spec:
  template:
    spec:
      securityContext:
        runAsUser: 10001
        runAsGroup: 10001
        fsGroup: 10001
      containers:
        - name: sendora
          env:
            - name: HOST
              value: "0.0.0.0"
            - name: DATA_DIR
              value: /data
            - name: SENDORA_DB_KEY_FILE
              value: /run/secrets/sendora/database.key
            - name: SENDORA_DB_INITIALIZE
              value: "false"
            - name: APP_URL
              value: https://files.example.com
            - name: SENDORA_TRUSTED_PROXIES
              value: 10.0.0.0/8
            - name: TZ
              value: UTC
            - name: SENDORA_SMTP_PASSWORD_FILE
              value: /run/secrets/sendora-config/smtp-password
            - name: SENDORA_PROVIDER_ENTRA_CLIENT_SECRET_FILE
              value: /run/secrets/sendora-config/entra-client-secret
          envFrom:
            - configMapRef:
                name: sendora-config
          volumeMounts:
            - name: database-key
              mountPath: /run/secrets/sendora
              readOnly: true
            - name: config-secrets
              mountPath: /run/secrets/sendora-config
              readOnly: true
      volumes:
        - name: database-key
          secret:
            secretName: sendora-db-key
            defaultMode: 0440
            items:
              - key: database.key
                path: database.key
        - name: config-secrets
          secret:
            secretName: sendora-secrets
            defaultMode: 0440
```

After changing the ConfigMap, restart the pod (`kubectl -n sendora rollout restart deployment/sendora`); values are only applied at startup. Full manifests: [`deploy/kubernetes.yaml`](https://github.com/mhenderik/sendora/blob/main/deploy/kubernetes.yaml). More in [Kubernetes Deployment](Kubernetes-Deployment).

## Not configurable through variables

- The session-signing secret (generated automatically, or `JWT_SECRET`).
- Uploaded logo, favicon and background images; themes.
- Email template texts and email languages: edit them under Admin → Email templates or import JSON ([Email and Notifications](Email-and-Notifications#email-templates-and-languages)).
- Interface translations: Admin → Languages ([Translations](Translations)).
- Per-user settings such as personal quotas, two-step exemptions and password-rotation exemptions (Admin → Users).
