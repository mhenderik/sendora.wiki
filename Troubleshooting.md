Common problems and their causes.

| Symptom | Cause and fix |
|---|---|
| `database missing; explicit initialization required` | New, empty data folder: start once with `SENDORA_DB_INITIALIZE=true` |
| `database key must be a restricted regular file` | Key readable by others or wrong owner: `chmod 0440` (container) or `0600`, owned by you/root. On Windows a key in a Windows folder always shows up as `rwxrwxrwx` in the container: keep the key in a Docker volume ([Installation: Docker](Installation-Docker#windows-powershell)) |
| `database cannot be read with supplied key` | Wrong or missing key for this database (since 0.1.4). Sendora has not changed the database: put the original key back and start again; never generate a new key for existing data |
| `required SQLCipher 4.20.0 engine unavailable` | Built against another SQLite; use the official image or build SQLCipher 4.20.0. With 0.1.3 or older this message could also mean a wrong key (see the row above) |
| Pod `Pending`, PVC `Pending`: "no storage class is set" / "unbound immediate PersistentVolumeClaims" | The cluster has no default StorageClass: set `storageClassName` on the PVC, mark a class as default, or create a matching PersistentVolume ([Kubernetes](Installation-Kubernetes)) |
| `chmod /data: operation not permitted` | Data folder not owned by UID 10001: `chown 10001:10001`, or the init container on local Kubernetes |
| `configuration: SENDORA_…` at start | A configured value is invalid, or a `_FILE` points to a missing file |
| Setup page asks for a code | Read it from the log (`docker logs …`, `kubectl logs …`, look for `setup code`; take the last line, it changes on every restart). Details: [First-run setup code](Accounts-and-Authentication#first-run-setup-code) |
| Sign-in returns 403 "cross-origin request refused" | You open Sendora on another address than `APP_URL`. `localhost`, `127.0.0.1` and `[::1]` (same scheme and port) count as one address when `APP_URL` is a loopback address; any other host must match `APP_URL` exactly |
| Links in emails point to localhost | `APP_URL` is not the public HTTPS address |
| Everybody is rate limited or blocked together | Behind a proxy without `SENDORA_TRUSTED_PROXIES` |
| Locked out after enabling "external login only" | Start with `SENDORA_FORCE_LOCAL_LOGIN=true`, fix the provider, remove the variable |
| Blocked your own address | Admin → Security → Unblock, add your network to the allowlist, or start with `SENDORA_DISABLE_IP_BANS=true` |
| Lost two-step verification | Use a recovery code; an admin can reset it; offline: `sendora-db mfa-reset` |
| Gmail shows another sender | Gmail replaces From addresses that are not a verified *Send mail as* alias |
| Entra: `AADSTS700016` application not found | Client ID is the Object ID; use the Application (client) ID |
| Entra: redirect URI rejected | Register exactly the callback URL shown in Admin → Login providers (Web platform); Entra accepts `http://` only for `localhost` |
