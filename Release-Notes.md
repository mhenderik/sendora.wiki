# Release notes

What is new in each Sendora release, newest first. This page covers the main features; every change, including the technical details, is in the [full CHANGELOG on GitHub](https://github.com/mhenderik/sendora/blob/main/CHANGELOG.md). Before upgrading, read [[Upgrades and backups|Upgrades-and-Backups]].

## 0.1.5 (2026-11-18)

- **Tamper-evident audit log**: always on and hash-chained, with a read-only auditor role, word search, CSV and JSON Lines export and offline verification (`sendora-db audit-verify`). Replaces the old 24-hour activity log. See [[Audit log|Audit-Log]].
- **Audit forwarding**: send audit records off the server to standard output, syslog or an HTTPS webhook.
- **Access review**: one overview of every account with role, sign-in methods, two-step status, password age and last sign-in, with export. See [[Compliance and privacy|Compliance-and-Privacy]].
- **Disable accounts** instead of deleting them: sign-in, sessions and share links stop at once, nothing is removed.
- **Your sessions**: see where you are signed in and sign out a single session or all others; administrators can sign a user out everywhere.
- **Personal data**: "Download my data", self-service account deletion and administrator erasure.
- **Password policy**: screening against common passwords (optional Have I Been Pwned check), maximum password age with banner and email reminders, and password history. See [[Accounts and authentication|Accounts-and-Authentication]].
- **Two-step verification**: new `optional` and `privileged` policies and a "set it up now" reminder for accounts without a second factor.
- **Administrator safeguards**: re-authentication before critical actions, idle sign-out, an optional IP allowlist, and no more silent account takeover (password and two-step resets go through the user by email).
- **Security emails**: users are told about password changes, added or removed second factors and sign-ins from a new browser.
- **Stronger file encryption**: each encrypted file is bound to its database record, and `sendora-db verify-files` checks every stored file. See [[Encryption]].
- **Theme editor and operations**: live theme preview, privacy and terms links, a readiness probe and optional Prometheus metrics.

**Also:** share names stay hidden until a password-protected share is unlocked; administrator statistics show counts only; stricter limits on share-password guessing; sturdier uploads and verified downloads; safer sign-in with external providers; signed release images with provenance and SBOM on Debian 13; a Kubernetes manifest with Pod Security "restricted" and NetworkPolicies. See the [[Hardening guide|Hardening-Guide]].

### Upgrade notes

- **Everyone must sign in again** after the upgrade, because sign-in tokens are now signed with new derived keys.
- **New defaults apply only to new installations** (two-step policy `optional`, password maximum age 365 days); existing installations keep their stored settings and nobody is forced to change a password at the upgrade.
- The account password minimum is raised to 8 and the audit retention to at least 90 days where lower values were stored.
- The old activity log is removed during the upgrade; `logging_enabled`, `log_retention_hours` and their variables are ignored.
- Administrators can no longer set another user's password; use "Send password reset link" (needs a verified email address and working outgoing email).
- Applying a database import requires the administrator's own local password.
- Sendora refuses to start when a secret file (JWT secret, SMTP password, provider client secret) is readable by the group or others, or when `JWT_SECRET` has fewer than 8 distinct characters.
- External sign-in providers are no longer reached through `HTTP_PROXY`/`HTTPS_PROXY`. Kubernetes users of `deploy/kubernetes.yaml` must replace the ingress namespace placeholder in the NetworkPolicies.

## 0.1.4 (2026-11-18)

- **Clearer key error**: a wrong or missing database key is now reported as such, instead of as a missing SQLCipher engine.
- **Windows instructions**: tested Docker and Kubernetes steps for Windows 11 with Docker Desktop and PowerShell.

## 0.1.3 (2026-11-17)

- **Version in the footer**: signed-in users see the running version; public pages still do not show it.

## 0.1.2 (2026-11-17)

- **Encrypted share files**: new uploads are stored encrypted (AES-256-GCM) with a key derived from the database key. See [[Encryption]].
- **Private shares**: administrators can no longer see or open other users' shares.
- **New design**: a floating "glass" interface with a dark mode.
- **Folder tree**: folder uploads and public shares show a collapsible tree with counts, sizes and progress.

**Also:** a clearer hint where to find the first-run setup code; no false startup warnings for Kubernetes service variables.

**Upgrade note:** keep the same database key when restoring or moving an instance, or files uploaded since 0.1.2 cannot be read; there is no rollback after the first encrypted upload without the pre-upgrade backup.
