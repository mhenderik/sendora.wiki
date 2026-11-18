What Sendora does to protect your data, what it leaves to you, its current limitations, and how to report a vulnerability.

For step-by-step hardening of a deployment (reverse proxy, HTTPS, trusted proxies, backups, monitoring) see the [Hardening-Guide](Hardening-Guide).

**Contents**

- [Please read first: how Sendora was made](#please-read-first-how-sendora-was-made)
- [Built-in protections](#built-in-protections)
- [Blocking repeated failed sign-ins](#blocking-repeated-failed-sign-ins)
- [Rate limits and abuse controls](#rate-limits-and-abuse-controls)
- [Operational caveats](#operational-caveats)
- [Known trade-offs](#known-trade-offs)
- [Remaining registration leak](#remaining-registration-leak)
- [Current limitations](#current-limitations)
- [Reporting a vulnerability](#reporting-a-vulnerability)

---

## Please read first: how Sendora was made

> Sendora is **vibe coded**: almost all of the code, tests and documentation were written by an AI coding assistant ([Claude Code](https://claude.com/claude-code)) in conversation with the maintainer, who is **not a software developer**.

What that means for you:

- The code has automated tests (Go and Node) and the behaviour was checked by hand, but **no professional developer or security specialist has reviewed it**, and there has been **no external penetration test**. Treat it accordingly, especially before exposing it to the internet or storing sensitive data in it.
- Security-sensitive parts such as passkeys (WebAuthn), single sign-on and the database encryption handling are tested against software test setups and have not been verified in every real-world environment.
- It is provided under the [MIT License](https://github.com/mhenderik/sendora/blob/main/LICENSE) **without warranty**.
- Reviews, bug reports and responsible disclosure from experienced developers are very welcome (see [CONTRIBUTING.md](https://github.com/mhenderik/sendora/blob/main/CONTRIBUTING.md) and [Reporting a vulnerability](#reporting-a-vulnerability)).

## Built-in protections

**Accounts and sign-in**

- Passwords are stored as bcrypt hashes (maximum 72 bytes).
- Per-account lockout: 5 wrong passwords or codes lock password sign-in for 15 minutes.
- Per-address blocking of repeated failures, see [below](#blocking-repeated-failed-sign-ins).
- Optional two-step verification with authenticator apps, passkeys/security keys and recovery codes.
- Sessions end after at most 30 days; reused refresh tokens sign out every session of the account; automatic sign-out after inactivity.
- Failed sign-ins take the same time whether or not the account exists.
- Usernames are restricted to plain ASCII letters, digits, `.`, `_` and `-`, so they cannot imitate other names or email addresses.
- External sign-in uses the authorization-code flow with PKCE, state and nonce; accounts are linked by the provider's stable ID, never by email.

Details: [Accounts-and-Authentication](Accounts-and-Authentication).

**First-run setup**

- Setup needs a one-time code from the server log (or `SENDORA_SETUP_CODE`), so a fresh instance cannot be claimed by whoever reaches it first.

**Data at rest**

- The database is encrypted with SQLCipher using an external key (`SENDORA_DB_KEY_FILE`). This covers database-held secrets and mail metadata and new database backups.
- Directories are created with mode 0700 and the database and managed files with 0600 where possible.

Details: [Upgrades-and-Backups](Upgrades-and-Backups#what-is-encrypted-and-what-is-not).

**Web interface**

- Served with a Content-Security-Policy (same origin only). HSTS is sent when requests arrive over HTTPS.
- Request-origin checks on state-changing requests.
- Public endpoints and pages do not reveal the version number. The running version is shown in the footer to signed-in users and to administrators under Statistics.

**Shares and files**

- Password-protected shares reveal only the share name before the password is entered. The unlock token expires after 2 hours, is bound to the current password and never leaves the site (`Referrer-Policy: no-referrer`).
- Previews use a fixed allowlist of content types and a sandboxing Content-Security-Policy. SVG, HTML and PDF are never shown inline.
- SHA-256 checks on upload and download; unchecked bytes are never served.
- File and share names may not contain invisible formatting or text-direction override characters (zero-width joiners are allowed); path segments are limited to 200 bytes; unsafe archive paths block a ZIP instead of being rewritten.
- Accepting an upload invitation is a POST, so link scanners that only fetch a link cannot use it up.
- A guest never receives the link of the share created from their upload; only the inviter does. An invitation cannot be used to publish files on your domain.
- Turning *Allow reverse shares* off also stops invitations already sent.

Details: [Sharing-and-Transfers](Sharing-and-Transfers).

**Activity log**

- Never records IP addresses, passwords, tokens, share link IDs or typed usernames.
- CSV export neutralises cells that a spreadsheet could read as a formula, also when they start with spaces, control characters or full-width operators.

**Database import**

- An imported database is treated as untrusted: its schema is not trusted, triggers and views are dropped, sessions and secrets are cleared, and file locations are rebased to this server's data directory. See [Upgrades-and-Backups](Upgrades-and-Backups#importing-a-database).

## Blocking repeated failed sign-ins

A fail2ban-style block per client address, on by default (`ip_ban_enabled`).

| Rule | Value |
| --- | --- |
| Trigger | **10 failed attempts within 10 minutes** from one address |
| What counts as a failure | wrong password, wrong two-step or recovery code, wrong share password |
| First block | **30 minutes** |
| Repeat offenders | each block twice as long: 30 min, 1 h, 2 h ... at most **24 hours** |
| Strikes forgotten | after 24 hours without a new block, or when an administrator unblocks the address |
| IPv6 | grouped by /64 prefix |

- A blocked address gets HTTP 429 with `Retry-After` on the sign-in-style routes: sign-in, two-step verification, share unlock, registration and password reset, invitation accept, setup, and the start of external sign-in.
- Public downloads, previews, token refresh and existing signed-in sessions keep working.
- Blocks are stored in the database (table `ip_bans`), so a restart does not lift them. A database import clears them.
- **Admin → Security** lists blocked addresses with an **Unblock** button, lets you switch the feature off, and keeps an allowlist (`ip_ban_allowlist`) of addresses or ranges that are never counted or blocked. Put your own network there; the screen shows your current address.
- The activity log records that a block happened, but never the address.
- It complements, and does not replace, the per-account lockout.
- **Recovery** if you blocked yourself: restart with `SENDORA_DISABLE_IP_BANS=true`.

> **Behind a reverse proxy, set `SENDORA_TRUSTED_PROXIES` first.** Without it every visitor appears to come from the proxy's address, so one attacker would block everybody. See the [Hardening-Guide](Hardening-Guide) and [Configuration](Configuration).

## Rate limits and abuse controls

- **Per-route-class rate limits**: sign-in, token refresh, share unlock, invitation accept, setup, two-step verification (30 per minute), and public downloads/previews each have their own budget, so flooding one does not block the others. Budgets are per client address (IPv6 grouped by /64).
- **Client address**: by default the TCP peer address; forwarded headers are ignored. With `SENDORA_TRUSTED_PROXIES` set, only those proxies are believed and the right-most untrusted forwarded address is used. Behind a proxy without it, all visitors share one budget.
- **Email**: a signed-in user may send at most **100** notification/invitation emails per hour; the whole instance at most **500** per hour. Download notifications are limited to one per share per minute. Outgoing mail goes through a bounded worker queue.
- **Text fields** of shares and invitations are length-limited.
- **Transfers**: uploads and downloads must keep an average of at least **16 KiB/s** after the first 90 seconds, or the connection is closed. There are three verified-download slots, and one address can hold at most two, so a single slow client can never block all downloads; a further parallel download from the same address waits up to 5 seconds. Downloads via POST are rate limited like GET downloads.
- **Open upload links**: an accepted link that never starts uploading releases its slot after one hour; the upload limit is checked again when uploading starts. Expired, unused guest invitations and guest accounts are removed automatically.
- **Registrations** that are never verified are deleted after 48 hours.

These measures, bounded work queues and the integrity checks are **not a complete abuse or denial-of-service defence**. Add proxy-level limits and monitoring rather than blindly trusting client-supplied forwarding headers.

## Operational caveats

- **Keep first-run setup private.** Protect administrator access and service secrets.
- **Never expose** the data directory, backups or raw SQLite files through a web server.
- **Share and invitation URLs are bearer capabilities**, including open upload links and the QR codes that encode them. Treat them as sensitive, add passwords when appropriate, and send passwords through a separate channel. Expiry cannot revoke a copy already downloaded.
- **Not zero-knowledge.** SQLCipher encrypts the database and new database backups, and since 0.1.2 new share files are encrypted too ([Encryption](Encryption)). Not encrypted: files uploaded before 0.1.2, upload staging, temporary download snapshots, branding images, old plaintext backups and some volume metadata. The running server has the key and access to plaintext data. Use volume encryption for the whole data directory.
- **Configure the canonical public HTTPS URL** (`APP_URL`) so cookie security, origin checks, OIDC callbacks, passkeys and email links agree.
- **Signing secret**: changing `JWT_SECRET` or applying security/session upgrades can require users to sign in again. It should never require recreating accounts.
- **Unlock tokens in URLs**: share unlock tokens appear as `?token=` in download and preview links. Configure the reverse proxy not to log query strings if that matters to you.
- **No antivirus, no bandwidth quota**, and no guarantee of external mail or provider availability.
- **Disk capacity**: per-user quotas cover stored and reserved bytes only. Upload staging, download snapshots and backups still compete for disk space; plan capacity separately.
- **Public operation** needs privacy and retention policies, abuse handling, monitoring, capacity limits, protected backups, tested restores, dependency updates, and validation of your real SMTP and OAuth integrations.
- **The database key** (`SENDORA_DB_KEY_FILE`) is the only secret that cannot be regenerated: losing it makes the database, its backups and the encrypted share files unreadable. Keep a separate, protected copy and never commit it.
- The name "Sendora" has not been checked for trademark or domain availability.

## Known trade-offs

These are documented, deliberate decisions, not undisclosed bugs:

- **Account lockout**: anyone who knows a username can lock that account's password sign-in for 15 minutes. Administrators can unlock it.
- **Invite tokens** are stored in the database in plain text (the database itself is encrypted).
- **Outgoing OpenID Connect requests** are not restricted; Sendora contacts whatever issuer an administrator enters. Only administrators can configure providers, so treat provider configuration as privileged.
- **Passkeys** are verified against a software authenticator and test vectors, not against every real device. Keep a recovery code.
- **Unlock token in query strings**, for the browser reasons described above.

## Remaining registration leak

Registration answers a taken email address exactly like a successful registration. Even so, with self-registration switched on, someone determined can still find out whether an address has an account: register a new name with that address, then try to sign in with it. Self-registration is **off by default**; keep it off or restrict it to your own domains if that matters.

## Current limitations

**Architecture**

- Storage is the local filesystem plus SQLite, with **exactly one application process per data directory**. High availability, multiple replicas, shared-storage scaling and object storage are not supported.
- Uploads use Sendora's own resumable PATCH API, not the tus protocol. There is no persistent browser upload manager guaranteed to survive page reloads.

**Accounts**

- Registration domain restrictions do not apply to external providers; use each provider's own tenant or domain controls.
- No SMS or email codes as a second factor (authenticator apps, passkeys/security keys and recovery codes exist).
- No LDAP login.
- No linking of additional login providers to an existing account (existing links can be removed). Because of this, an administrator can only switch off local login after an external login was linked at the first external sign-in.
- Microsoft Entra ID: single tenant only, no sovereign clouds. Sendora does not enforce Conditional Access or app assignment itself, and signing out does not end the Microsoft session.

**Files**

- No end-to-end encryption of shared files. New share files are encrypted at rest by the server (see [Encryption](Encryption)), but there is no built-in encryption of old files, upload staging, temporary snapshots or the volume.
- No antivirus scanning and no bandwidth quotas. Per-user storage quotas are implemented.
- QR codes support links up to 213 bytes.
- The gallery uses full-size images, not generated thumbnails. Previews are not checksum-verified and are unavailable for shares with a download limit. Test gallery and preview behaviour in real browsers in your deployment.
- Browser-verified large downloads depend on browser support (File System Access API over HTTPS) and on temporary disk space on the server.

**Operations**

- The activity log is best effort and asynchronous; a crash can lose the latest entries. It does not replace external audit logging.
- Database-only backups do not replace full storage backups. Importing a database restores the database only; share files must be copied separately.
- There is no PWA and no stock-photo background integration.
- Real SMTP delivery, OAuth provider configuration, browser behaviour, reverse-proxy settings and disaster recovery must be validated for each deployment. Automated tests do not establish production readiness.

## Reporting a vulnerability

Please **do not** open a public issue for a security problem.

1. Use GitHub's private vulnerability reporting for the repository: the **Security** tab → **Report a vulnerability** at [github.com/mhenderik/sendora](https://github.com/mhenderik/sendora/security).
2. Include the version or commit, how to reproduce the problem, and what an attacker gains.
3. Do **not** include real user data or credentials.

You can expect an acknowledgement within a few days. Please allow reasonable time for a fix before you disclose the problem publicly.

**Supported versions**: only the latest release (or the `main` branch) receives security fixes.

**In scope**

- the Go server and the web interface,
- authentication (passwords, MFA, OIDC) and sessions,
- shares and uploads,
- the database encryption handling,
- the import and backup tooling,
- the container image and example manifests.

**Out of scope**

- problems that need an already compromised server, administrator account or database key,
- denial of service through unlimited traffic (put a proxy in front and set `SENDORA_TRUSTED_PROXIES`, see [Configuration](Configuration)),
- social engineering,
- missing hardening of your own deployment (see the [Hardening-Guide](Hardening-Guide)).

The policy itself is in [SECURITY.md](https://github.com/mhenderik/sendora/blob/main/SECURITY.md).
