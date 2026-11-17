# Encryption

Sendora encrypts data at rest in two layers (shared files since version 0.1.2). Both use one external key that you provide; nothing is stored in the application itself.

## The key

`SENDORA_DB_KEY_FILE` points to a file with exactly **32 random bytes** (for example `head -c 32 /dev/urandom > db.key`). The file must be a regular file, not world-accessible or group-writable, and owned by root or the user running Sendora. The key is never logged.

Whoever has this key can read everything. Keep a copy somewhere safe: without it neither the database nor the stored files can be recovered.

## Database: SQLCipher 4.20.0

The whole database file is encrypted with SQLCipher (AES-256-CBC, HMAC-SHA512 on every 4096-byte page, random salt per file). This includes accounts, password hashes, MFA secrets, share metadata, settings (SMTP password, OIDC client secrets) and the event log. Sendora refuses to start if the SQLCipher engine is missing and never falls back to plain SQLite, and it refuses to overwrite an existing plaintext, empty or unreadable database. Backups made in the admin interface are encrypted with the same key.

## Shared files: chunked AES-256-GCM

Files stored for a share are encrypted too, in a way that adds almost no cost to an upload:

- During an upload the chunks are collected as before. When the upload is finished, the file is encrypted **while it is copied to its final place**, so there is no extra pass over the data. The SHA-256 integrity check is computed in that same pass.
- Each file gets its own random key, derived (HKDF-SHA256) from a master key that is itself derived from the database key and a random per-file salt.
- Data is split in 64 KiB chunks, each sealed with AES-256-GCM using hardware AES where the CPU has it. Every chunk is authenticated, and the position of the chunk and "this is the last chunk" are part of the authentication, so modified, reordered or truncated files are detected and refused.
- Downloads and previews are decrypted on the fly. Seeking still works, so video/audio scrubbing and resumed downloads keep working.

### What this protects, and what it does not

Protects against: someone who gets a copy of the data volume, a disk, a snapshot or a backup, but not the key.

Does not protect against: someone who can read the key file or the running process, or a compromised administrator account.

Short-lived plaintext exists on the server by design:

- upload chunks in the upload folder until the upload is completed;
- the temporary snapshot made while preparing a verified download or ZIP (deleted right after use).

### Backups, moving and keys

Database backups do not contain the share files, and the files are encrypted with a key derived from the database key. To restore or move an instance, copy the share folders **and keep the same `SENDORA_DB_KEY_FILE`**. The database import re-encrypts the database with the key of the server it runs on, but it cannot re-encrypt the files: if you import into a server with a different key, files uploaded since 0.1.2 become unreadable (older plain files are not affected). Rotating the key has the same effect.

### Existing installations

Files uploaded before this version stay readable and are not changed. Only new uploads are encrypted. The database records per file whether it is encrypted, so old and new files can live side by side.

### Notes for operators

- Changing the key makes existing encrypted files unreadable. Do not rotate it without a migration (there is no tool for that yet).
- The file key follows the database key; there is no separate file-key setting.
- Administrators cannot open other users' shares from the interface, but anyone with access to the host and the key can read the data.
- Branding images (logo, favicon, backgrounds) are not encrypted.
