How people get accounts in Sendora and how they sign in: local passwords, sessions, two-step verification and external sign-in (Microsoft Entra ID, OpenID Connect, Google, GitHub).

This page is for users and administrators. For the code behind it see [Authentication-Internals](Authentication-Internals). Every setting mentioned here can also be set from the environment or a Kubernetes ConfigMap; see [Configuration](Configuration).

**Contents**

- [Account types](#account-types)
- [Registration](#registration)
- [Usernames](#usernames)
- [Account password policy](#account-password-policy)
- [Password lockout](#password-lockout)
- [Storage quotas](#storage-quotas)
- [Sessions](#sessions)
- [Automatic sign-out after inactivity](#automatic-sign-out-after-inactivity)
- [Two-step verification (MFA)](#two-step-verification-mfa)
- [External sign-in](#external-sign-in)
- [Microsoft Entra ID step by step](#microsoft-entra-id-step-by-step)
- [OpenID Connect, Google and GitHub](#openid-connect-google-and-github)
- [External-login-only mode](#external-login-only-mode)
- [The Source column in the user list](#the-source-column-in-the-user-list)

---

## First-run setup code

A fresh Sendora has no accounts, and whoever reaches it first could otherwise claim it. So the setup page (`/setup`) asks for a **one-time setup code** that only someone with access to the server's log (or the deployment's environment) can read.

While the database contains no accounts, Sendora writes this line to its log (standard output) at every start:

```
first-run setup code: UFVZ-3CHS-6QS5 (enter it on the setup page; it changes on every restart until setup is done)
```

Enter the code on `/setup` together with the administrator's username, name, email and password. The code is not case-sensitive.

### Where to read it

| How you run Sendora | Command |
|---|---|
| Docker | `docker logs sendora 2>&1 \| grep "setup code" \| tail -1` |
| Docker Compose | `docker compose logs sendora \| grep "setup code" \| tail -1` |
| Kubernetes, also when Argo CD or Flux deploys it | `kubectl -n sendora logs deploy/sendora \| grep "setup code"`: the log of the running pod, not the Git repository or the ConfigMap |
| systemd | `journalctl -u <your unit> \| grep "setup code"` |
| From source | the terminal where you started `sendora` |

### Rules

- **Only while no account exists.** After the administrator is created, no code is printed and `/setup` refuses every request.
- **A generated code changes on every restart** (12 random characters, shown as `XXXX-XXXX-XXXX`). After a restart or a pod rollout, read the **last** matching log line. If the log has rotated away, restart Sendora (for Kubernetes: `kubectl -n sendora rollout restart deploy/sendora`) to get a fresh code.
- **Choose your own code** with the environment variable `SENDORA_SETUP_CODE` (at least 12 characters, trimmed and upper-cased). A shorter value is ignored without a warning and a generated code is used instead. A fixed code is **also printed to the log**; it only saves you from reading a changing one. Remove the variable after setup (see the [Hardening guide](Hardening-Guide)).
- **A wrong code** gives `403 invalid setup code: use the code printed in the server log`.
- **Brand-new data folder:** the database must be created first, so the very first start also needs `SENDORA_DB_INITIALIZE=true`. Set it back to `false` after setup.

### Keep it private

Until the administrator exists, **anyone who can read the log and open the setup page can take over the instance.** Finish setup right after the first start, restrict who can read pod or container logs in the meantime, and do not publish a new instance before it is set up. The setup page shows a short hint with the same places to look.

## Account types

| Type | How it is created | How it signs in |
| --- | --- | --- |
| **Local account** | First-run setup, public registration, or an administrator (Admin → Users) | Username or email address plus password, optionally a second step |
| **Provider account** | Automatically at the first sign-in through an external provider (if the provider allows it) | Only through that provider; it has no local password until the user sets one |
| **Guest** | Created automatically when someone accepts an upload invitation (see [Sharing-and-Transfers](Sharing-and-Transfers#reverse-shares-and-open-upload-links)) | A single-use, limited session for one upload; never a normal sign-in |

Accounts created at first external sign-in are always ordinary users, never administrators.

## Registration

Public registration (self-registration) is **off by default**. Administrators control it in Admin → Settings:

| Setting | Key | Default | Effect |
| --- | --- | --- | --- |
| Allow self registration | `allow_self_registration` | off | Shows the *Register* link on the sign-in page |
| Require email verification | `require_email_verification` | on | A new account must confirm its address with a code sent by email before it can sign in |
| Registration domains | `registration_email_domains` | empty (any domain) | Restricts public registration to the listed email domains |

Registration domains:

- One domain per line, exact domains only. Subdomains are **not** included: `example.com` does not allow `mail.example.com`.
- Only public registration is restricted. Accounts created by administrators and by external login providers are not affected. Use the provider's own tenant or domain controls for those.

Privacy behaviour:

- A **taken username** is reported as taken.
- A **taken email address** gets exactly the same answer as a successful registration. No account is created and no mail is sent. This stops casual probing of which addresses have accounts. A determined person can still find out by registering and then trying to sign in (see [Security-Notes](Security-Notes#remaining-registration-leak)). If that matters to you, keep registration off or restrict it to your own domains.
- Failed sign-ins take the same time whether or not the account exists.

Clean-up: accounts created through public registration that never confirmed their address are deleted after **48 hours**. An existing account that changes its address is never removed.

Email delivery (verification codes, password reset, welcome mails) needs working SMTP; see [Email-and-Notifications](Email-and-Notifications).

## Usernames

New usernames may only contain:

- the letters `a`–`z` and `A`–`Z`,
- digits `0`–`9`,
- dot `.`, underscore `_` and hyphen `-`,
- 1 to 64 characters.

This rules out look-alike letters from other alphabets, invisible characters and anything that could pass for an email address on the sign-in form. Existing accounts keep their names. Usernames are compared without regard to upper and lower case.

Accounts created at first external sign-in get a username derived from the provider's user name (or the part of the email address before the `@`). Characters that are not allowed are removed and a number is appended if the name is already taken (`jan`, `jan2`, `jan3` ...).

## Account password policy

Admin → Settings → **Account password policy** applies to **local account passwords**. It is separate from the [share password policy](Sharing-and-Transfers#share-passwords).

| Setting | Key | Default |
| --- | --- | --- |
| Minimum length (1–72) | `account_password_min_length` | 8 |
| Require an upper-case letter | `account_password_require_upper` | off |
| Require a lower-case letter | `account_password_require_lower` | off |
| Require a digit | `account_password_require_digit` | off |
| Require a symbol | `account_password_require_symbol` | off |

The server enforces the policy everywhere a local password is set:

- first-run setup,
- public registration,
- password reset,
- profile changes, including a provider-created account that adds its first local password,
- users created or edited by an administrator.

Further rules:

- Passwords are always limited to **72 bytes** (a bcrypt limit) and must be valid UTF-8.
- Existing accounts are **not** forced to change their password. Their current password keeps working until it is next changed; signing in never checks the policy.
- The forms show the requirements live while typing.
- If the stored policy is corrupt, the server refuses password changes rather than accepting anything.

Password reset (*Forgot password*) sends a link that is valid for one hour. It only works for a verified email address.

## Password lockout

- **Five** consecutive failed password attempts lock that account's password sign-in for **15 minutes**.
- Wrong two-step codes, recovery codes and passkey attempts count towards the same lock. Only a fully successful sign-in (including the second step) resets the counter.
- An administrator can unlock the account early in Admin → Users (**Unlock local login**). The user list shows *Local login locked until ...* for a locked account.
- Sign-in through an external provider and sessions that are already signed in are **not** affected by the lock.

This is a deliberate trade-off: anyone who knows a username can lock that account's password sign-in for 15 minutes. It is separate from, and complements, the per-address blocking of repeated failures described in [Security-Notes](Security-Notes#blocking-repeated-failed-sign-ins).

Test password reset and your account-management procedures before you open the instance to the public.

## Storage quotas

Every account has a storage quota.

- Admin → Settings → **Default storage quota (GB)** applies to every user that follows the default. Changing it immediately affects all those users, including existing accounts.
- In Admin → Users an administrator can give one user a **personal override** instead.
- Values use decimal gigabytes: **1 GB = 1,000,000,000 bytes**. The editors keep byte precision (up to nine decimal places) and accept a decimal point or a comma.
- **Zero means zero storage**, not unlimited.
- New installations (including a fresh container volume) start with a default of **10 GB**.
- An upgraded database keeps its previous 10 GiB allowance (**10.73741824 GB**) until an administrator changes the default; the upgrade never silently rounds or lowers limits. Limits that differed from the old default stay overrides. An old explicitly assigned limit that happened to equal the old default cannot be told apart and becomes "follows the default"; you can make it explicit again in Admin → Users.

What counts towards the quota:

- stored share files, **plus** bytes reserved by uploads that are still running or incomplete, so parallel or unfinished uploads cannot get past the limit;
- uploads by guests through an upload invitation count against the **inviting user's** quota.

What the quota does **not** do:

- Lowering a limit never deletes files and does not stop uploads that were already admitted; it only blocks new uploads that would exceed it.
- It does not limit bandwidth, and it does not cover encrypted backups, branding images or temporary download snapshots. Monitor the real free space on your disk separately.

## Sessions

- A session lasts at most **30 days** after signing in. Using Sendora keeps the session alive within that time but never beyond it, so a stolen or forgotten browser cannot stay signed in forever.
- Access tokens live 15 minutes and are renewed silently with a refresh token.
- **Each refresh token works once.** If an already used token is presented again more than **60 seconds** later, Sendora assumes it was copied: it signs out **all** sessions of that account and records `session_reuse_detected` in the activity log. Within those 60 seconds (two tabs refreshing at the same time, a lost response) the old token is only refused.
- Changing your email address, password or two-step settings keeps the original sign-in time, so it never extends the 30-day limit.
- Accounts that sign in only through an external provider lose their session at the next refresh when that provider is disabled or their link to it is removed.
- Provider-only accounts cannot get a local password through *Forgot password*. Setting a password or changing the email address in their profile requires a sign-in within the last **10 minutes**; otherwise Sendora asks them to sign in again.
- Signing out ends the Sendora session only. It does not end the user's session at the external provider (for example the Microsoft single sign-on session).
- Changing the signing secret (`JWT_SECRET`) or certain security upgrades can require everyone to sign in again. Accounts are never lost by this.

## Automatic sign-out after inactivity

Users are signed out after a period without activity.

| Setting | Key | Default | Range |
| --- | --- | --- | --- |
| Admin → Settings → Automatic sign-out | `idle_logout_minutes` | 60 | Whole minutes 0–10080 (one week); `0` = never |

How it works:

- It applies to every account, including accounts that only sign in through a provider. Guest sessions are exempt.
- The browser watches mouse, keyboard, touch and scroll activity, shared across all open tabs.
- **One minute before** the limit a dialog warns and offers **Stay signed in**.
- After the limit the user lands on the sign-in page with a notice and returns to the same page after signing in again.
- A running upload or download is never counted as inactivity and is never interrupted. While transfers run, the session is renewed silently.
- Downloads handed to the browser's own download manager cannot be observed. Sendora assumes they stay busy for `max(60 seconds, size ÷ 2 MB/s)`, at most 6 hours.
- On the server, a refresh token older than the limit plus a **20-minute grace period** is refused and deleted. This is an approximation based on the age of the refresh token, not an exact idle timer.
- A corrupt stored value falls back to the default of 60 minutes rather than switching the protection off.

## Two-step verification (MFA)

Administrators can add a second sign-in step for **local accounts**. Settings live in Admin → Settings → **Multi-factor authentication**; per-user overrides are in Admin → Users. Users manage their own factors in **Profile → Security**.

### Methods

| Method | Details |
| --- | --- |
| **Authenticator app (TOTP)** | Open standard RFC 6238: HMAC-SHA-1, 6 digits, 30-second steps, ±1 step of clock drift allowed. Works with any authenticator app (Google or Microsoft Authenticator, Authy, 1Password, Bitwarden, Aegis, Apple Passwords). No external service is involved. |
| **Passkeys and security keys (WebAuthn)** | Up to **10** per user: Touch ID, Windows Hello, a phone passkey, YubiKey or another FIDO2 key. The stronger method: it resists phishing sites that relay codes. |
| **Recovery codes** | **10 one-time codes**, shown **once** at enrolment. Work for both methods. |

Any registered factor satisfies the second step. The TOTP secret and the hashed recovery codes are stored in the encrypted database. SMS and email codes are deliberately **not** offered.

Switch the methods on or off with `mfa_totp_enabled` and `mfa_webauthn_enabled` (both on by default). If no method is enabled, nobody can be required to enrol.

### Global policy

| `mfa_policy` | Meaning |
| --- | --- |
| `off` (default) | MFA is completely disabled: no second step, no enrolment, per-user settings ignored. Also the **emergency switch** if everybody is locked out. |
| `optional` | Users may enrol themselves in Profile → Security. |
| `admins` | Required for administrators. |
| `all` | Required for every local account. |

A corrupt stored policy fails closed to `all`.

### Per-user setting

Each user is `inherit` (default), `required` or `exempt`:

- **required** forces MFA for that account even when the global policy is only `optional`.
- **exempt** is never forced to enrol, for example a service account. An exempt user who did enrol still has to use the factor. Setting someone to exempt is logged.

| Global ↓ / User → | inherit | required | exempt |
| --- | --- | --- | --- |
| `off` | no MFA | no MFA | no MFA |
| `optional` | optional | required | optional |
| `admins` | required for admins, optional for others | required | not forced |
| `all` | required | required | not forced |

### Enrolment

1. Go to **Profile → Security** and choose an authenticator app or a passkey.
2. Sendora asks for your account password again (it does this for every sensitive action: setup, removal, new recovery codes).
3. For an authenticator app, scan the code and confirm the setup with a code from the app.
4. Write down the **10 recovery codes** shown. They are shown only once and stored only as hashes.

Every change to your factors signs out your account's other sessions.

### Signing in with MFA

1. Enter your username and password (and, if your address is not verified yet, the email verification code).
2. Sendora answers with a short-lived (**5 minutes**), single-use step token instead of a session. No refresh token exists before the second step is done.
3. Enter a code, a recovery code, or use your passkey.

- Each code can be used once (replay protection).
- Wrong codes count towards the password lockout (5 failures lock for 15 minutes).
- MFA requests have their own rate limit: 30 per minute per client.

### Required but not enrolled yet

- The user can sign in but only reaches the profile and the enrolment screens until a factor is added.
- This starts at the next sign-in or token refresh (within 15 minutes), not in the middle of a page.
- A user for whom MFA is required cannot remove their last factor.
- An administrator cannot switch the policy to `admins` or `all` before enrolling their own account (or exempting themselves). Recommended order: **off → optional → enrol yourself → admins or all**.

### Passkey requirements and caveats

- The application URL must be a **secure origin**: `https://` with a domain name (set `APP_URL`), or `http://localhost` for development. Browsers refuse IP addresses. With anything else, passkeys stay switched off, and Profile → Security says so.
- The passkey is bound to the host name of `APP_URL`. **Changing the domain later makes existing passkeys unusable**, so keep another way in (recovery codes, an authenticator app).
- Sendora asks for user verification (PIN, fingerprint) but does not require it. It uses attestation `none` and does **not** check which authenticator model is used; any model is accepted.
- Supported key types: ES256, EdDSA and RS256.
- A signature counter that does not increase (a possibly cloned key) is rejected.
- Registration and sign-in challenges are random, single use, expire after 5 minutes and are kept in memory only. After a restart, simply start the step again.
- Failed passkey attempts count towards the password lockout.
- The passkey verifier is small and built into Sendora. It is tested against a software authenticator and standard signature checks but has **not** been verified against real hardware and browsers in this project. **Try a real passkey or security key, and keep a recovery code, before making MFA mandatory.**

### What MFA does not cover

- Guests and accounts that sign in only through an external provider (Entra ID, OpenID Connect, Google, GitHub). Use the provider's own MFA and Conditional Access.
- TOTP does not protect against phishing sites that relay codes in real time. Passkeys do.

### Recovery

| Situation | What to do |
| --- | --- |
| Lost phone or key | Sign in with a recovery code, then set up a new factor. |
| A user is locked out completely | An administrator opens Admin → Users and chooses **reset MFA**. All of the user's factors and sessions are removed. |
| The only administrator is locked out | Use the offline reset below. |
| Everybody is locked out | Set `mfa_policy` to `off` (for example with `SENDORA_MFA_POLICY=off` in the environment, see [Configuration](Configuration), or directly in the database). |

**Offline MFA reset for one user** (stop Sendora first):

```sh
sendora-db mfa-reset \
  -source /srv/sendora/data/sendora.db \
  -key-file /run/secrets/sendora/database.key \
  -user admin
```

This removes all factors and sessions of that user. `-key-file` defaults to the `SENDORA_DB_KEY_FILE` environment variable. The Docker image contains `sendora-db` at `/usr/local/bin/sendora-db`; run it in a separate, offline container against the stopped instance's data.

### MFA audit events

When the activity log is on, MFA writes `mfa_enrolled`, `mfa_removed`, `mfa_login_ok`, `mfa_failed`, `mfa_reset` and `mfa_policy_changed`. Codes, secrets and credential IDs are never logged.

---

## External sign-in

Administrators add providers in **Admin → Login providers → Add provider**. Supported types:

| Type | Use for |
| --- | --- |
| **Microsoft Entra ID** | Your organisation's Microsoft 365 / Entra tenant (single tenant only) |
| **OpenID Connect** | Any standard OIDC provider (Keycloak, Authentik, Authelia, Okta, ...) |
| **Google** | Google accounts |
| **GitHub** | GitHub accounts (OAuth) |

Common fields:

| Field | Meaning |
| --- | --- |
| Name | Text on the sign-in button |
| Client ID / Client secret | From the provider's app registration. Leaving the secret empty when editing keeps the stored secret. |
| Enabled | Shows the button and allows sign-in |
| Create accounts on first login | If on, an unknown identity gets a new ordinary account. If off, only identities that are already linked can sign in. This is separate from public local registration. |
| Use verified provider email for new accounts (never auto-link) | Not for Entra ID. If on and the provider says the address is verified, a **new** account gets that address. If another account already uses the address, the sign-in is refused ("email already has an account; use its existing login"). |

Rules that apply to every provider:

- **Callback URL.** After saving, the provider list shows the exact callback URL. It has the form `https://files.example.com/api/auth/oidc/<provider-uuid>/callback`. Register exactly this URL at the provider.
- The callback URL is built from `APP_URL` (or Admin → Settings → application URL). Without a trusted HTTPS application URL (only `http://localhost` is allowed without HTTPS) external sign-in cannot start.
- Sendora uses the authorization-code flow with **PKCE (S256)** and a state value; OIDC-based providers also use a nonce. Implicit flow is not used.
- Identities are linked by the provider's stable subject ID, never by email address. **Existing local accounts are never linked automatically by matching email**, and there is not yet a way to link an additional provider to an existing account. Existing links can be removed.
- Local password sign-in stays available for local accounts. A newly created provider account has no local password at first.
- Once accounts are linked to a provider, its **type, issuer/tenant and client ID cannot be changed**. Create a new provider instead. Rotating the secret and disabling the provider are supported. Deleting and recreating a provider is not a transparent migration: the new provider has a new ID and existing links do not move.
- Changing the type, client ID or issuer requires entering the client secret again, so a stored secret is never sent to a different issuer.
- Revoking a user at the provider does not immediately end a Sendora session that was already issued (see [Sessions](#sessions)).
- Registration domains do not apply to external providers.
- Automated tests use a simulated provider. They do not replace testing your real registration, redirect URI, tenant policies and secret lifecycle.

**Providers from configuration.** Providers can also be defined with `SENDORA_PROVIDER_<ID>_<FIELD>` environment variables (fields `TYPE`, `NAME`, `CLIENT_ID`, `CLIENT_SECRET`, `ISSUER_URL`, `TENANT_ID`, `ENABLED`, `ALLOW_REGISTRATION`, `TRUST_EMAIL`, `ICON`; secrets also as `_FILE`). Such providers show the badge *Managed by configuration*, cannot be edited or deleted in the interface, and have a stable callback URL `https://files.example.com/api/auth/oidc/config-<id>/callback` (`<id>` in lower case). Note that `ALLOW_REGISTRATION` defaults to **false** here, while the *Add provider* form starts with it switched on. Details in [Configuration](Configuration).

## Microsoft Entra ID step by step

Sendora supports one organisational tenant per provider. You need the **Directory (tenant) ID**, the **Application (client) ID** and a **client secret value**.

### 1. Prepare Sendora

Set the public HTTPS address first, for example `APP_URL=https://files.example.com`, and restart. The callback URL is derived from it.

### 2. Register the application in Entra

1. Open the Microsoft Entra admin center → **App registrations** → **New registration**.
2. Name: for example `Sendora`.
3. Supported account types: **Accounts in this organizational directory only** (single tenant).
4. Redirect URI: you can leave it empty for now (you get the exact URL from Sendora in step 4). If you fill it in, choose platform **Web**.
5. Click **Register**.

### 3. Collect the IDs and create a secret

On the app's **Overview** page, copy:

| Use this | Not this |
| --- | --- |
| **Directory (tenant) ID** (a GUID) | the tenant's domain name, `common`, `organizations` |
| **Application (client) ID** (a GUID) | the *Object ID* of the app registration or enterprise application |

Then open **Certificates & secrets** → **New client secret**, choose a lifetime and copy the secret **Value** immediately. Do not use the *Secret ID*; it is not the secret. Note the expiry date: when the secret expires, sign-in stops working until you enter a new one in Sendora.

No Microsoft Graph API permissions are needed. Sendora asks only for `openid profile email`.

### 4. Add the provider in Sendora

1. Admin → **Login providers** → **Add provider**.
2. Type: **Microsoft Entra ID**.
3. Name: the text for the button, for example `Microsoft`.
4. **Directory (tenant) ID**: the tenant GUID from step 3.
5. **Client ID**: the Application (client) ID.
6. **Client secret**: the secret Value.
7. Tick **Enabled**. Decide whether **Create accounts on first login** should be on.
8. Click **Save**.
9. Copy the **Callback URL** shown in the provider list, for example `https://files.example.com/api/auth/oidc/0f3c2a6e-1b2d-4c5e-9f00-123456789abc/callback`. The UUID belongs to the saved Sendora provider; it is **not** the client ID or the tenant ID.

### 5. Register the callback URL in Entra

In the app registration → **Authentication** → **Add a platform** → **Web** (or edit the existing Web platform), paste the callback URL exactly into **Redirect URIs** and save.

### 6. Apply your access policies

In Entra, configure who may use the app and how:

- To allow only certain users or groups, open **Enterprise applications** → your app → **Properties**, set **Assignment required** to *Yes* and assign users or groups. Sendora itself does not enforce app assignment.
- Apply MFA and Conditional Access policies as required. Sendora does not enforce Conditional Access itself; the tenant is authoritative.

### 7. Test

Sign in with a real test user, and test failures as well (an unassigned user, a disabled user). Do this before public launch.

### How Entra sign-in behaves

- **Only the configured tenant** is accepted, including guest (B2B) users if your tenant lets them in. `common`, `organizations`, `consumers`, personal-account authorities, arbitrary hosts and plain-HTTP issuers are rejected. The authority is always `https://login.microsoftonline.com/<tenant-guid>/v2.0`. Sovereign clouds (for example Azure Government, Azure China) are not supported.
- Tokens are checked for signature, issuer, audience, expiry, nonce, v2.0 format, tenant, and the immutable object ID.
- Accounts are linked by **tenant ID + object ID**, never by email address or user principal name, which can change.
- The Sendora MFA settings do not apply to Entra sign-in. Use the tenant's MFA and Conditional Access.
- Signing out of Sendora does not sign the user out of Microsoft.

### The Entra user name as an unverified email address

Sendora ignores the token's `email` claim. Instead:

- The Entra **user name** (`preferred_username`, normally the user principal name such as `jan@example.com`) becomes the account's email address when it looks like an email address and no other account uses it.
- Guest user names of the form `name_example.com#EXT#@tenant.onmicrosoft.com` are not mailboxes and are not used.
- The address is stored as **unverified**. It is used only for display and notifications.
- It is never used to link or find accounts, and an unverified address cannot be used for a password reset.
- An account with an empty email address gets it at its next sign-in. An existing address is never overwritten.
- Users can enter and verify a different address in their profile afterwards.

## OpenID Connect, Google and GitHub

Register the exact callback URL shown in Sendora at the provider for all of them.

### Generic OpenID Connect

1. Create a confidential client (client ID and secret) at your provider, with the authorization-code flow.
2. In Sendora choose type **OpenID Connect** and enter the **Issuer URL**, for example `https://auth.example.com/realms/main`. Sendora reads `<issuer>/.well-known/openid-configuration`, so the server must be able to reach the issuer.
3. Enter the client ID and secret, save, and register the callback URL at the provider.

Scopes: `openid profile email`. The issuer URL may use `http://`, but use HTTPS for real deployments. Provider configuration is a privileged, trusted setting: Sendora contacts whatever issuer an administrator enters.

### Google

1. In the Google Cloud console create an **OAuth client ID** of type **Web application**.
2. Add the Sendora callback URL under **Authorized redirect URIs**.
3. In Sendora choose type **Google** and enter the client ID and secret. No issuer URL is needed (`https://accounts.google.com` is used).

### GitHub

1. In GitHub → Settings → Developer settings → **OAuth Apps** → *New OAuth App*.
2. Set **Authorization callback URL** to the Sendora callback URL.
3. Generate a client secret and enter the client ID and secret in Sendora with type **GitHub**.

Sendora requests `read:user` and `user:email`. The account's primary GitHub email address is used only if it is verified and *Use verified provider email* is on.

## External-login-only mode

Admin → Settings → **Local login** (`local_login_enabled`) can switch off username/password sign-in.

When local login is off:

- Password sign-in, public registration and password reset are disabled.
- Still working: external providers, existing sessions, first-run setup, guest uploads by invitation and share passwords.

Safety checks:

- You can only switch it off when an enabled provider exists **and your own account is linked to it**.
- While it is off, Sendora refuses actions that would leave no administrator able to sign in externally (disabling or deleting the last provider an administrator uses, removing such a link, and similar).
- Because providers cannot yet be linked to existing accounts, an administrator can only use this mode with an account that was created or linked at its first external sign-in.

**Risk:** if the external provider later stops working, nobody can sign in. Keep **at least two administrators** linked to the provider.

**Recovery** if the provider is broken:

1. Restart Sendora with the environment variable `SENDORA_FORCE_LOCAL_LOGIN=true`. A warning is logged at startup.
2. Sign in with a local account.
3. Fix the provider or switch local login back on.
4. Remove the variable and restart.

The variable does not change the stored setting in the database.

## The Source column in the user list

Admin → Users has a **Source** column that shows where each account can sign in from:

| Shown | Meaning |
| --- | --- |
| Local | The account has a local password |
| Microsoft Entra ID / OpenID Connect / Google / GitHub | The account is linked to a provider of that type |
| Local + Microsoft Entra ID (etc.) | Both: a local password and a provider link |
| — | Neither (for example a provider account whose link was removed) |

The user list also shows badges for **Admin**, **MFA** (two-step verification is on), **MFA required** and **MFA exempt** (the badges for MFA appear only when MFA is enabled).
