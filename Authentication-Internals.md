How sign-in, second factors, external providers and sessions work inside the server, with the file and function for each rule.

See also: [Request flow](Request-Flow#auth-middleware) · [Architecture](Architecture#sessions-stateless-access-tokens-rotating-refresh-tokens) · user docs in [`docs/authentication.md`](https://github.com/mhenderik/sendora/blob/main/docs/authentication.md)

All code below is in `internal/app/` unless stated otherwise.

## Overview

```
POST /api/auth/login ──► password ok? ──no──► 401 "invalid credentials" (+ failure counter)
                              │yes
                     email verified? ──no──► 403 {needs_verification:true}
                              │yes
                     second factor due? ──yes──► 200 {mfa_required, mfa_token, methods}
                              │no                       │
                              │            POST /api/auth/mfa/totp | recovery | webauthn/finish
                              ▼                         ▼
                     sessionResponse: refresh cookie + {access_token, user}
```

## Usernames

| Rule | Code |
|---|---|
| New usernames: 1–64 ASCII letters, digits, `.`, `_`, `-` (`msgInvalidUsername`) | `names.go` → `validUsername`; used by `setup`, `register`, `createUser` |
| Unique regardless of letter case (index `users_username_nocase`); skipped with a warning when the DB already has case-only duplicates | `internal/store/username_case.go` → `migrateUsernameCase` |
| Login matches case-insensitively, exact case preferred (`ORDER BY username=? DESC`) | `auth.go` → `login` |
| Login also accepts an email address if exactly one non-guest account has it | `login` |
| Guests (`is_guest=1`) can never log in with a password | `login` (`is_guest=0` in queries) |
| Accounts created by a sign-in provider get a name derived from the provider (see below); `validUsername` is not applied there | `providers.go` → `resolveExternalUser` |

## Setup code (first run)

`server.go` → `New`: when the `users` table is empty, `setupCode` is `SENDORA_SETUP_CODE` (upper-cased, at least 12 characters) or a fresh `newSetupCode()` (12 characters from an alphabet without look-alikes, shown as `XXXX-XXXX-XXXX`), printed to the log. A generated code changes on every restart until setup is done.

`auth.go` → `setup`: refuses when any user exists, validates username, compares the code with `subtle.ConstantTimeCompare`, checks the account password policy, then inserts the first (admin) user with `INSERT ... WHERE NOT EXISTS (SELECT 1 FROM users)` so two parallel setups cannot both win.

## Local login and lockout

`auth.go` → `login` (only when local login is enabled: `requireLocalLogin` in `local_login.go`):

1. Look up the account. Unknown account or no local password: compare against `dummyHash` (equal timing), log `login_failed` without the typed name, `rejectLogin` (300 ms delay, 401).
2. Take `lockStripe(&s.loginLocks, userID)` and **reload** the user (aliases share one counter).
3. Locked (`login_locked_until > now`) → dummy compare, 401.
4. bcrypt compare (the `QueryRow` connection is already released).
5. Update `login_failures`/`login_locked_until` with an optimistic condition on `password_hash`, `email`, `must_change_password` (a concurrent credential change makes the update miss → 401).

| Constant | Value | Where |
|---|---|---|
| Failures before lock | 5 | `login`, `mfa.go` → `noteAuthFailure` |
| Lock duration | 15 min | same |
| Counter reset | after the lock expires the next failure counts as 1; success resets | same |

The counter is shared by password, TOTP, recovery code, WebAuthn and the password confirmation in MFA settings (`confirmMFAPassword`). When a second factor is due, a correct password does **not** reset the counter — only `completeMFALogin` → `clearAuthFailures` does. Administrators can unlock: `POST /api/users/{id}/unlock-login` → `auth_policy.go` → `unlockLogin`. Address-level blocking is separate ([Request flow](Request-Flow#ip-blocking)).

## Account passwords

`account_policy.go` → `requireAccountPassword` applies the `account_password_*` settings (min length, upper/lower/digit/symbol). bcrypt limits passwords to 72 bytes; `bcrypt.GenerateFromPassword` errors are answered with 400.

Self-service changes (`auth.go` → `updateMe`): changing password or email needs `current_password`. Accounts without a local password (provider-only) instead need a sign-in less than 10 minutes ago (`recentSignIn`, checked against the token's `auth_time`) → else 403 `msgRecentSignIn`.

## Email verification and password reset

| Flow | Code | Notes |
|---|---|---|
| Registration | `register` | Needs `allow_self_registration`, allowed domain (`registration_email_domains`), SMTP configured. Always requires email verification (`verify := true`). A taken email answers like success (no enumeration); a taken username is reported. Accounts are marked `pending_registration=1`. |
| Verify code | `sendVerification`, `verifyEmail` | 6-digit code, 30 min, max 5 attempts per 30 min (`verification_attempts`), 1 mail/min per user+address. Success clears `pending_registration` and continues with `sessionOrChallenge`. |
| Forgot password | `forgotPassword` | Always 200. Only verified, unique, non-guest addresses with a local password; 1/min per user; token valid 1 h (`password_resets`, hash stored); links only from a trusted base URL (`emailBaseURL`). |
| Reset | `resetPassword` | Consumes the token with `DELETE ... RETURNING`, sets the password, clears lockout, deletes all resets and **all refresh tokens**. A `kind='welcome'` token also marks the email verified. |

Unverified self-registrations older than 48 h are deleted by `maintain` ([Mail and background jobs](Mail-and-Background-Jobs#the-maintenance-job)).

## Multi-factor authentication

Policy (`mfa.go`, header comment):

| Setting / column | Values | Meaning |
|---|---|---|
| `mfa_policy` (setting) | `off`, `optional`, `admins`, `all` | Corrupt value → `all` (`mfaGlobal`). `off` disables the gate and enrolment entirely. |
| `users.mfa_policy` | `inherit`, `required`, `exempt` | Per-user override; unknown values fail closed to required (`mfaRequired`). |
| `mfa_totp_enabled`, `mfa_webauthn_enabled` | `true`/`false` | Method switches. WebAuthn also needs a usable app URL (`webauthnAvailable`). |

* `mfaGate(u)` — the login needs a second step: not a guest, has a local password, policy not `off`, and has an enabled factor.
* `mfaRequired(u)` / `mfaEnrollRequired(u)` — policy obliges a factor but the user has none. Then the access token gets `mfa_enroll: true` and only enrolment routes work ([Request flow](Request-Flow#auth-middleware)).
* Provider-only accounts and guests are outside Sendora's MFA.

### mfa_token

`mfaToken`: JWT HS256 `{sub, purpose:"mfa", jti, credential, exp: +5 min}`. `parseMFAToken` checks signature, purpose, expiry and that `jti` is not in `mfaUsed` (in-memory `mfaTracker`). After a successful factor, `mfaUsed.mark(jti, exp)` makes the token single use. The `credential` claim is compared with the reloaded user, so a password change during the 5 minutes kills the token.

### TOTP

`totp.go`: RFC 6238, HMAC-SHA-1, 6 digits, 30 s, ±1 step. `verifyTOTPLogin` stores the matched counter in `user_totp.last_counter` with `WHERE last_counter<?`, so each code works once. Enrolment: `mfaTOTPBegin` (password required, stores an unconfirmed secret) → `mfaTOTPConfirm` (code) → recovery codes created if the user had none.

### Recovery codes

`mfa.go`: 10 codes of 16 symbols from a 32-letter alphabet (80 bits), stored as `sha256("sendora-recovery:" + code)` in `user_recovery_codes`; `verifyRecoveryCode` sets `used_at` atomically. `mfaRecoveryRegenerate` replaces all codes.

### WebAuthn

HTTP wiring in `mfa_webauthn.go`, verification in [`internal/webauthnlite`](https://github.com/mhenderik/sendora/blob/main/internal/webauthnlite/verify.go):

* RP ID and origin come from `APP_URL` / `application_url` via `webauthnlite.RPFromAppURL` (https with a DNS name, or http on localhost).
* Challenges live in memory (`waCeremonies`): single use, 5 min, max 4096 entries. Login challenges are keyed by the mfa_token `jti`.
* `VerifyAssertion` checks client data type, challenge, origin, RP ID hash, user-presence flag, signature, and returns `ErrCounterRegression` when the signature counter did not increase (treated as failure).
* Registration accepts attestation `none` and `packed` without trust-chain evaluation; max 10 keys per user (`waMaxCredentials`).

### Factor changes

`mfaFactorsChanged`: `mfa_epoch = mfa_epoch + 1` (changes `credentialVersion`, so all access tokens die), delete all refresh tokens, issue a new session for the caller that keeps the original session start. Admin reset: `mfaReset` (`POST /api/users/{id}/mfa/reset`). Offline reset: `sendora-db mfa-reset` → `store.ResetUserMFA`.

## External sign-in (OIDC, Entra, Google, GitHub)

`providers.go`. Provider types: `oidc` (issuer URL), `google` (issuer `https://accounts.google.com`), `github` (OAuth2 + GitHub API), `entra` (Microsoft, tenant GUID). Validation: `validProvider`, `normalizeEntra` (`entra.go`).

### Flow

| Step | Code | Detail |
|---|---|---|
| Start | `oidcStart` | Provider must be enabled. `oauthConfig` requires a trusted base URL (`emailBaseURL`), else 502. Sets cookies `oidc_state` (`<uuid>:<random>`), `oidc_nonce`, `oidc_pkce` (path `/api/auth/oidc`, 10 min, HttpOnly, Lax) and redirects with PKCE S256 (+ nonce for OIDC types). |
| Callback | `oidcCallback` | Checks all three cookies, `state` equality and UUID prefix, clears the cookies, exchanges the code with the PKCE verifier. GitHub: `githubIdentity` (user ID as subject; primary email with its verified flag). Others: ID token verified for the client ID, nonce compared, claims via `oidcIdentity`. |
| Entra checks | `entra.go` → `oidcIdentity` | Issuer equals the configured one, `tid` equals the tenant, `ver` is `2.0`, `oid` is a non-nil UUID. Subject becomes `<tenant>:<oid>`. Entra email claims are ignored. |
| Account | `resolveExternalUser` | See linking rules. |
| Session | `issueSession` then redirect `/?oidc=1` | Only the refresh cookie is set; the SPA then calls `/api/auth/refresh` for an access token. Errors redirect to `/?auth_error=<message>`. |

There is no Sendora MFA step and no password lockout for provider sign-ins.

### Account linking rules (`resolveExternalUser`)

Runs under `lockStripe(&s.identityLocks, "external-identities")`.

1. **Existing link** — row in `user_auth_providers` for `(provider_id, provider_user_id = subject)` → that user (guests refused). For Entra, an empty account email is filled once from the UPN as **unverified**.
2. **No link: email is never used to link.** An email is only taken over when the provider is not Entra, `trust_email` is on and the provider says it is verified. If that address already belongs to an account → refuse ("email already has an account; use its existing login").
3. Entra without email: `entraUPNEmail` uses `preferred_username` if it looks like an unused address and is not a B2B `#EXT#` name; stored unverified.
4. `allow_registration` off → "no account linked to this login".
5. Create the user with `password_hash=''` and a username from the provider username, the email local part or `user` (characters outside `[a-zA-Z0-9._-]` removed, numeric suffix until unique), and insert the link — in one transaction.

Links are created **only** here. Users can remove a link (`auth.go` → `unlinkProvider`) but not add one to an existing local account. Guards: the last login method cannot be unlinked; with local login off, an enabled external link must remain, and the last external administrator is protected (`local_login.go` → `refuseLastExternalAdmin`).

Providers set by `SENDORA_PROVIDER_<ID>_*` are `managed=1` and read-only in the admin screen ([Configuration loader](Configuration-Loader#managed-providers)). The type, client ID or issuer of a provider with linked accounts cannot change (`updateProvider`, `applyProviderConfig`).

## Access token

`auth.go` → `accessTokenAt`, HS256 with `Server.Secret`:

| Claim | Meaning |
|---|---|
| `sub` | User ID (string). |
| `purpose` | `access` (other token kinds use `mfa`, `share`). |
| `jti` | Random ID; makes each token unique for the revocation list. |
| `credential` | `credentialVersion(u)` = HMAC-SHA256(secret, `id:passwordHash:email:mustChange` + `:mfa<epoch>` when epoch ≠ 0) — `security.go`. |
| `auth_time` | Original sign-in time; carried over on refresh. Used by `recentSignIn` checks (`requestAuthTime`). |
| `exp` | now + 15 min. |
| `mfa_enroll` | `true` when MFA is required but not set up; restricts the token to enrolment routes. Decided at issue time, so a stricter policy applies at the next login/refresh. |

Logout (`logout`) puts the access token hash into `revoked_access_tokens` until its expiry and deletes the presented refresh token.

## Refresh tokens

### Issue

`issueSessionSince(w, r, u, start)`: random 32-byte token; its SHA-256 goes into `refresh_tokens(hash, user_id, expires_at = start+30d, issued_at = now, session_started = start)`. The `INSERT ... SELECT ... FROM users WHERE id=? AND password_hash=? AND email=? AND must_change_password=?` fails if credentials changed meanwhile (→ "session changed; log in again"). Cookie: `refresh`, path `/api/auth`, HttpOnly, `SameSite=Lax`, `Secure` when HTTPS or the app URL is https.

`sessionStartOf(r)` keeps the original start when a profile or MFA change re-issues the session, so neither the 30-day cap nor `auth_time` restart.

### Rotation (`refresh`)

All in one transaction (settings read before `Begin`):

1. `DELETE FROM refresh_tokens WHERE hash=? AND expires_at>? RETURNING user_id, issued_at, session_started`.
2. Not found → reuse check (below).
3. Session older than 30 days (from `session_started`, else `issued_at`) → end.
4. Guest: invitation must still be open. Provider-only account: must still have an enabled linked provider. Non-guest: idle check.
5. Record the old hash in `refresh_spent(hash, user_id, spent_at, expires_at)`.
6. Insert the new token with the same `session_started`; commit; set cookie; answer `{access_token, user}`.

"End" (`end()`) commits the deletion, clears the cookie and answers 401 "session expired".

`auth_time` in the new access token is `session_started`; older rows without it give `auth_time` 0 (no "recent sign-in").

### Reuse detection

If the presented token is not in `refresh_tokens` but is in `refresh_spent`:

| Time since it was rotated | Action |
|---|---|
| < 60 s (`refreshReuseGrace`) | Treated as a race (two tabs, lost response): 401, cookie **not** touched (it may already hold the new token). |
| ≥ 60 s | Token was copied: delete **all** `refresh_tokens` and `refresh_spent` rows of that user, log `session_reuse_detected`, clear cookie, 401. |

Spent rows expire with the session and are removed by `maintain`.

### Idle logout

`idle.go`: setting `idle_logout_minutes` (0–10080, default 60, 0 = off; corrupt value → 60). `idleExpired(minutes, issued_at, now)` is true when the refresh token was last rotated longer ago than the window plus a 20-minute grace (`idleRefreshGrace`; access tokens live 15 minutes, so an active browser rotates more often). The server cannot see individual requests; the browser side (`web/src/idle.mjs`) handles warning and logout in an open tab.

### Other session kills

| Event | Effect | Code |
|---|---|---|
| Password or email change (self or admin), password reset | delete refresh tokens, resets, verifications; `credential` changes | `updateMe`, `updateUser`, `resetPassword` |
| Admin "force reset" | `must_change_password=1`, delete refresh tokens | `forceReset` |
| MFA factor change/reset | epoch bump + delete refresh tokens | `mfaFactorsChanged`, `mfaReset` |
| Database import | all sessions, resets, verifications, revocations, bans and the stored JWT secret are cleared | `internal/store/import.go` → `clearImportedSecrets` |
