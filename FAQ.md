Short answers to common questions.

**Is it free?** Yes, MIT licensed.

**Does it phone home?** No. It only contacts your SMTP server and the sign-in providers you configure.

**Can I run more than one instance for high availability?** No. Sendora uses SQLite with process-local locks; run exactly one instance and make backups.

**What is encrypted?** The database (SQLCipher) and, since 0.1.2, new share files (AES-256-GCM). Files uploaded earlier, upload staging, temporary download snapshots and branding images are not, and nothing is end-to-end encrypted: the server holds the key. See [Encryption](Encryption).

**What if I lose the key?** The database, its backups and the encrypted share files cannot be read anymore. Keep copies of the key in a safe place, and keep using the same key when you restore or move an instance.

**Can administrators see my shares?** No. Only the uploader can see, edit or delete a share and read its download history. Anyone with access to the server itself and the key can still read the data.

**How big can uploads be?** The default limit is 2048 MB per share (`SENDORA_MAX_SHARE_SIZE`, in MB; 0 = no limit), within each user's storage quota. Uploads are chunked and resumable.

**Do guests need an account to upload to me?** No. Send an invitation or an open upload link; the share created from their upload belongs to you, and only you get its link.

**Can I translate it?** Yes, without rebuilding: download a language as JSON under Admin → Languages, translate, import. Ready-made files (including Japanese, German, French, Spanish, Italian, Portuguese, Polish, Frisian, Esperanto and a few fun ones) are in [custom-translations](https://github.com/mhenderik/sendora/tree/main/custom-translations).

**Can I use Microsoft 365 / Entra ID accounts?** Yes, single-tenant Entra ID, plus generic OpenID Connect, Google and GitHub.

**Why "vibe coded"?** The maintainer missed features in existing tools and built Sendora with an AI coding assistant. Reviews and contributions from experienced developers are very welcome.
