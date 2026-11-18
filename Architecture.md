The big picture: one Go process serves the API and the embedded Vue app, stores everything in one SQLCipher database plus a data directory, and runs its own background jobs.

See also: [Code layout](Code-Layout) · [Request flow](Request-Flow) · [Data model and migrations](Data-Model-and-Migrations)

## One binary

| Piece | Where | Notes |
|---|---|---|
| Entry point | [`main.go`](https://github.com/mhenderik/sendora/blob/main/main.go) → `main` | Reads the DB key, opens the store, builds `app.Server`, starts jobs, runs `http.Server`. |
| Frontend | `//go:embed all:web/dist` in `main.go` | The Vite build (`web/dist`) is compiled into the binary; `fs.Sub(distFS, "web/dist")` is passed to `app.New`. Build the frontend **before** `go build`. |
| SPA fallback | [`internal/app/server.go`](https://github.com/mhenderik/sendora/blob/main/internal/app/server.go) → `spa` | Any non-`/api/` path serves a file from the embed or `index.html`, with the SPA Content-Security-Policy (`spaCSP`). Unknown `/api/...` paths answer JSON 404. |
| Router | `internal/app/server.go` → `Router` | [chi v5](https://github.com/go-chi/chi). All API routes are under `/api`. |
| Version | `main.go` → `var version = "dev"` | Set at build time with `-ldflags`. |

Startup order in `main`:

1. `JWT_SECRET`, if set, must be ≥ 32 characters, otherwise `log.Fatal`.
2. `store.ReadDatabaseKey(SENDORA_DB_KEY_FILE)` — exactly 32 raw bytes, restricted file permissions ([`internal/store/cipher.go`](https://github.com/mhenderik/sendora/blob/main/internal/store/cipher.go)).
3. `store.OpenEncryptedRecovering(DATA_DIR, key, SENDORA_DB_INITIALIZE=="true", ...)` — opens the DB, finishes or rolls back an interrupted database import, runs the schema and migrations ([`internal/store/import_swap.go`](https://github.com/mhenderik/sendora/blob/main/internal/store/import_swap.go)).
4. `app.New` — signing secret, configuration from the environment (`applyConfig`), IP bans, first-run setup code, crash leftovers cleanup (`internal/app/server.go` → `New`).
5. Trusted proxies, `SENDORA_FORCE_LOCAL_LOGIN`, `RunJobs`, then `ListenAndServe` on `HOST:PORT` (default `127.0.0.1:8080`).

## Diagram

```
                 browser (Vue SPA)                      SMTP server     OIDC / GitHub
                        |                                    ^                ^
          HTTPS (reverse proxy, optional)                    |                |
                        v                                    |                |
+------------------------------------------------------------------------------------+
| sendora process                                                                     |
|                                                                                     |
|  net/http.Server --> chi Router                                                     |
|                       |  Recoverer -> security -> maintenanceMode                   |
|                       |  /api/... handlers (auth, admin groups)    spa() for the rest|
|                       v                                                             |
|        +-------------- app.Server ----------------+     background goroutines:      |
|        | JWT secret, rate limits, IP bans,         |     - RunJobs: maintain() /10min|
|        | lock stripes, mail queue, event log       |       + daily backup            |
|        +-------------------------------------------+     - RunDownloadMail worker    |
|                       |                                  - 4 mail queue workers      |
|                       v                                  - event log writer          |
|        store.Store  (database/sql, ONE connection)                                  |
+------------------------|-----------------------------------------|------------------+
                         v                                         v
            DATA_DIR/sendora.db (SQLCipher 4.20.0)   DATA_DIR/shares, uploads, backups, ...
```

## Database: SQLCipher with ONE pooled connection

* Driver: a narrow fork of `mattn/go-sqlite3` in [`third_party/go-sqlite3`](https://github.com/mhenderik/sendora/blob/main/third_party/go-sqlite3/SENDORA_PATCH.md), linked only against the system SQLCipher 4.20.0 via `pkg-config` (`sqlcipher_link.go`). The `libsqlite3` build tag is rejected at compile time (`sqlcipher_forbid_system.go`). The driver installs the key with `sqlite3_key` before any PRAGMA (`sqlite3.go`, `CipherKey`).
* Opener: `internal/store/cipher.go` → `openCipherDB` sets `db.SetMaxOpenConns(1)` and `SetMaxIdleConns(1)`, DSN options `_busy_timeout=5000`, `_foreign_keys=on`, `_txlock=immediate`, and refuses to open unless `PRAGMA cipher_version` starts with `4.20.0 `.
* `internal/store/store.go` → `initSchema` sets `foreign_keys=ON`, `journal_mode=WAL`, `busy_timeout=5000`, `temp_store=MEMORY`. These are per-connection PRAGMAs; with a single connection they apply everywhere.

### The single-connection rule

> **Never run a query through `s.St.DB` while a transaction (`*sql.Tx`) or a result set (`*sql.Rows`) is open on the same goroutine.**

Why it deadlocks: `database/sql` hands the only connection to the open `Tx` (until `Commit`/`Rollback`) or to the open `Rows` (until `Close` or the last `Next`). A second `s.St.DB.Query/Exec/QueryRow` asks the pool for a connection, none is free, and `database/sql` waits — for a connection that the waiting goroutine itself holds. No timeout applies (SQLite's `busy_timeout` works at file-lock level, not in Go's pool), so the request hangs forever and every other request queues behind it.

What counts as "a query" is easy to miss. These helpers all use the DB:

| Helper | File |
|---|---|
| `Store.Setting`, `SettingBool`, `SettingInt`, `SetSetting`, `ValidMailLanguage`, `ValidUILanguage`, `UserStorageUsage` (opens its own Tx) | `internal/store/*.go` |
| `userByID`, `fillMFA`, `userHasFactor`, `mfaGate`, `idleLogoutMinutes`, `secureCookies`, `emailBaseURL`, `baseURL`, `localLoginEnabled`, `usernameOf` | `internal/app/*.go` |
| `logEvent` (may refresh cached settings) | `internal/app/eventlog.go` |

Patterns the code uses to obey the rule:

* Read settings **before** `Begin` — `internal/app/auth.go` → `refresh` reads `idleLogoutMinutes()` first and passes the value into `idleExpired`.
* Collect rows into a slice, `rows.Close()`, then do follow-up work — `internal/app/auth.go` → `listUsers`, `internal/app/jobs.go` → `maintain`.
* Inside a transaction use the `Tx` variants — `store.StorageUsageTx(tx, id)` in `internal/app/uploads.go` → `createUpload`; `scanUser(tx.QueryRow(...))` in `refresh` and `acceptInvite`.
* Do slow or DB-using preparation outside the Tx — `claimShareDir` runs before the completion transaction (`internal/app/share_ids.go`).
* Call `fillMFA`, `logEvent`, `clearRefreshCookie` only after `Commit` (comments in `refresh` say so).

Because there is only one connection, keep transactions short and never do disk or network work while holding one. `removeShareIf` (`internal/app/shares.go`) renames the share folder to `.deleting-*` inside the Tx (fast) and deletes it after the commit.

`_txlock=immediate` makes every `Begin` a `BEGIN IMMEDIATE` (write lock up front). Several handlers additionally start with a no-op write such as `UPDATE users SET id=id WHERE id=?` to make "take the write lock, then re-check" explicit (`deleteUser`, `removeShareIf`, `acceptInvite`, `createUpload`).

## Sessions: stateless access tokens, rotating refresh tokens

| Token | Lifetime | Storage | Code |
|---|---|---|---|
| Access token (JWT HS256, `purpose=access`) | 15 min | Browser memory, `Authorization: Bearer` | `internal/app/auth.go` → `accessTokenAt` |
| Refresh token (64 hex chars) | rotated on every refresh; session capped at 30 days (`sessionMaxAge`) | `HttpOnly` cookie `refresh`, path `/api/auth`, `SameSite=Lax`; SHA-256 hash in `refresh_tokens` | `issueSessionSince`, `refresh` |
| MFA token (JWT, `purpose=mfa`) | 5 min, single use | Response body between the two login steps | `internal/app/mfa.go` → `mfaToken` |
| Share unlock token (JWT, `purpose=share`) | 2 h | `X-Share-Token` header or `?token=` | `internal/app/shares.go` → `shareToken` |

Access tokens are validated without a session lookup, but each request still checks `revoked_access_tokens` (filled by logout) and compares the `credential` claim with `credentialVersion(user)` — an HMAC over ID, password hash, email, `must_change_password` and the MFA epoch (`internal/app/security.go`). Changing any of those invalidates all access tokens at once. Details: [Authentication internals](Authentication-Internals).

The signing secret is `JWT_SECRET` or, if unset, a random value stored as setting `jwt_secret` (group `secret`) — `internal/app/server.go` → `New`.

## Background work

| Worker | Started by | What |
|---|---|---|
| Maintenance | `RunJobs` (`internal/app/jobs.go`) | `maintain()` once at start, then every 10 minutes; daily encrypted backup and pruning when `backups_enabled`. |
| Download notification outbox | `RunDownloadMail` (`internal/app/mail.go`) | One worker, wakes every second or on `downloadMailWake`; persistent queue in `download_mail_outbox`. |
| Mail queue | `queueMail` (`internal/app/mailguard.go`) | 4 goroutines reading a 256-slot channel; full queue drops the message with a log line. |
| Event log writer | `logEvent` (`internal/app/eventlog.go`) | One goroutine, 1024-slot channel, drops on overflow. |

All SMTP sending (queue workers, outbox, synchronous sends) shares `mailSlots` (8 concurrent). See [Mail and background jobs](Mail-and-Background-Jobs).

## Where state lives

Everything persistent is in `DATA_DIR` (default `./data`, `/data` in Docker). `openStore` creates the directories with mode `0700` and the database with `0600` (`internal/store/store.go`).

```
DATA_DIR/
  sendora.db            SQLCipher database (+ -wal, -shm)
  sendora.db.pre-import previous database during/after an import swap (removed at next good start)
  import-pending          marker while an import swap is in progress
  .verified-download-*    temporary download snapshots (removed after serving and at startup)
  shares/<long_id>/       one folder per share; files stored as "<idx>_<name>"
  shares/.deleting-*      share folders moved aside for deletion (removed at startup)
  uploads/<session id>/   resumable upload staging: "<idx>.part"
  backups/                sendora-encrypted-*.db, sendora-preimport-*.db, sendora-plain-*.db (test fixtures),
                          .pending-* (backup in progress), .import-* (import upload/prepare temp)
  branding/               logo.<ext>, favicon.<ext>
  backgrounds/            uploaded login backgrounds (random hex names)
```

In memory only (lost on restart, by design): rate-limit buckets, failed-attempt counters before a ban, used MFA token IDs, WebAuthn challenges, download-mail throttle, cached settings for the event log. Persistent bans are in `ip_bans`.

The database key is **never** in `DATA_DIR`: it comes from `SENDORA_DB_KEY_FILE`. Losing it makes the database, its backups and the encrypted share files unrecoverable.

## Single instance

Sendora assumes one process per data directory: in-memory rate limits and locks, a single SQLite writer, and startup cleanup of `.verified-download-*` and `.deleting-*` (`New`) would all break with two replicas on the same volume.
