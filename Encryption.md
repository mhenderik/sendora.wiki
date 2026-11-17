# Encryption

Sendora encrypts data at rest in two layers . Both use one external key that you provide; nothing is stored in the application itself.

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

## How it works in detail

### Keys

```
SENDORA_DB_KEY_FILE            32 random bytes, read once at start-up
  |
  +-- as is --------------------------> SQLCipher raw key: the database file
  |
  +-- HKDF-SHA256, info "sendora share file encryption v1"
        |
        file master key              32 bytes, kept in memory only, never stored
          |
          +-- per file: HKDF-SHA256(master, salt = the file's own 32 random bytes,
                                    info "sendora share file key")
                |
                file key             used only for this one file (AES-256-GCM)
```

Because every file has its own random salt, every file has its own key. Compromising or guessing one file key says nothing about the others, and the same key never encrypts two files, so the nonces below can never repeat across files.

### The stored file

An encrypted share file on disk looks like this:

| Bytes | Content |
|---|---|
| 0-3 | Magic `SNDF` |
| 4 | Format version (`1`) |
| 5-36 | Random salt for this file (32 bytes) |
| 37 and on | Chunks, one after the other |

Each chunk holds up to **65,536 bytes** of file data followed by a **16-byte** GCM authentication tag. Only the last chunk may be shorter, and an empty file is a single empty chunk. The stored size is therefore always `37 + file size + 16 x number of chunks`, which Sendora checks against the size recorded in the database before it opens a file.

Every chunk is sealed with AES-256-GCM:

- **Nonce** (12 bytes): four zero bytes followed by the chunk number as a big-endian 64-bit integer.
- **Additional authenticated data**: one byte, `1` for the last chunk and `0` for every other chunk.

This makes the file tamper-evident as a whole, not only per chunk. Changing any byte fails that chunk's tag. Swapping or reordering chunks fails because the chunk number is part of the nonce. Cutting off the end fails because the new last chunk was sealed as "not last". Appending data fails because the old last chunk was sealed as "last". A file made with another key fails every tag.

### Writing: what happens at upload

1. While you upload, the data arrives in resumable pieces and is collected as plain `.part` files in the upload folder. This stays plain on purpose: it must support resuming at any offset, and it is short-lived.
2. When the upload is completed, Sendora makes **one pass** over each `.part` file. It reads 64 KiB at a time (looking one chunk ahead to know which chunk is the last), seals the chunk, and writes it through a 256 KiB buffer into the final file in the share's folder. The final file is created exclusively (it must not exist yet) with mode `0600`.
3. In the same pass the **SHA-256 of the plain data** is computed. It is compared with the checksum your browser calculated before uploading, and stored in the database for later download checks.
4. The database row for the file records `enc = 1`, the plain size and the plain SHA-256. The `.part` files are removed once the share has been committed.

This is why adding a file is not a heavy step: there is no extra read or write compared to before. The work added is AES-GCM, which uses the processor's AES instructions on current CPUs and runs at gigabytes per second, far faster than the disk or the network.

### Reading: what happens at download and preview

1. For an encrypted file Sendora opens the file, checks the stored size against the database, reads the header and derives the file key.
2. A reader presents the file as plain, seekable data. When a part of the file is asked for (a normal download, an HTTP `Range` request, a video scrub, a resumed download), only the chunks that contain those bytes are read and decrypted, one at a time. Seeking to the middle of a 4 GB video costs one 64 KiB chunk, not the whole file.
3. If a tag does not verify, the read fails and the download is blocked with the existing "file integrity check failed" error. Sendora never serves data that failed authentication.
4. Verified downloads and ZIP downloads decrypt while copying into a temporary snapshot, and compare the plain SHA-256 with the stored value before anything is sent. The snapshot is plain, lives in the data directory only for the duration of the download and is deleted afterwards.

### What stays visible

- The file name is part of the name on disk (`<number>_<original name>`), and the folder name is the share's ID. File names and the share structure are also in the database, which is encrypted separately.
- The stored size reveals the plain size to within a few bytes. There is no padding.
- Modification times and the number of files in a share are visible to anyone who can read the volume.

### What is not covered

- Files uploaded before version 0.1.2 stay as they are (`enc = 0`) until they expire or are removed.
- The `.part` files during an upload and the temporary download snapshots are plain.
- Branding and background images are plain.
- There is no per-user key and no end-to-end encryption: the server holds the key, so whoever controls the running server or the key file can read the files.

### Backups, moving and keys

Database backups do not contain the share files, and the files are encrypted with a key derived from the database key. To restore or move an instance, copy the share folders **and keep the same `SENDORA_DB_KEY_FILE`**. The database import re-encrypts the database with the key of the server it runs on, but it cannot re-encrypt the files: if you import into a server with a different key, files uploaded since 0.1.2 become unreadable (older plain files are not affected). Rotating the key has the same effect.

### Existing installations

Files uploaded before this version stay readable and are not changed. Only new uploads are encrypted. The database records per file whether it is encrypted, so old and new files can live side by side.

### Notes for operators

- Changing the key makes existing encrypted files unreadable. Do not rotate it without a migration (there is no tool for that yet).
- The file key follows the database key; there is no separate file-key setting.
- Administrators cannot open other users' shares from the interface, but anyone with access to the host and the key can read the data.
- Branding images (logo, favicon, backgrounds) are not encrypted.
- Encrypted files cannot be read by a version without file encryption. After the first encrypted upload, going back to such a version means restoring a backup.
