What Sendora protects, what it does not, and what you must do yourself.

## Built in

- Database encrypted with SQLCipher and an external key; encrypted, verified backups
- Short-lived access tokens, rotating refresh tokens with reuse detection, 30-day absolute sessions, idle sign-out
- Two-step verification (authenticator app, recovery codes, passkeys and security keys)
- Account lockout and address blocking after repeated failed sign-ins; rate limits per route
- Strict Content-Security-Policy, cross-origin request checks, no inline scripts
- Uploaded files are always downloaded as attachments; previews only for safe image, audio and video types
- One-time first-run setup code; usernames limited to ASCII; settings validated
- No IP addresses, passwords or tokens in the activity log

## Your responsibility

- Keep the **database key** safe and backed up off the server.
- Serve Sendora over **HTTPS** (`APP_URL`) and set `SENDORA_TRUSTED_PROXIES` behind a proxy.
- Keep self-registration off unless you need it (it can reveal whether an address has an account).
- Configure SPF/DKIM for your mail domain.
- Keep the image up to date.

## Known limitations

Sendora is vibe coded and has **not been independently reviewed or penetration tested**. Passkeys have not been verified with every real device. Someone with many IP addresses can slow down downloads. See [SECURITY.md](https://github.com/mhenderik/sendora/blob/main/SECURITY.md) to report a vulnerability privately, and [docs/security.md](https://github.com/mhenderik/sendora/blob/main/docs/security.md) for details.
