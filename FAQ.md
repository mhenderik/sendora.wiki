Short answers to common questions.

**Is it free?** Yes, MIT licensed.

**Does it phone home?** No. It only contacts your SMTP server and the sign-in providers you configure.

**Can I run more than one instance for high availability?** No. Sendora uses SQLite with process-local locks; run exactly one instance and make backups.

**What is encrypted?** The database (SQLCipher) and, since 0.1.2, new share files (AES-256-GCM). Files uploaded earlier, upload staging, temporary download snapshots and branding images are not, and nothing is end-to-end encrypted: the server holds the key. See [Encryption](Encryption).

**What if I lose the key?** The database, its backups and the encrypted share files cannot be read anymore. Keep copies of the key in a safe place, and keep using the same key when you restore or move an instance.

**Can administrators see my shares?** No. Only the uploader can see, edit or delete a share and read its download history. Anyone with access to the server itself and the key can still read the data. The [audit log](Audit-Log) shows administrators and auditors when shares are created, changed or downloaded, but names them only as `share#N`.

**Why must everyone sign in again after upgrading to 0.1.5?** Tokens are now signed with separate derived keys, so old tokens stop working. Accounts and shares are not affected. See [Upgrading to 0.1.5](Upgrades-and-Backups#upgrading-to-015).

**Is there an audit log?** Yes, since 0.1.5: always on, tamper-evident, readable by administrators and a read-only auditor role, with export and forwarding to syslog or a webhook. See [Audit log](Audit-Log).

**Can I verify the image I run?** From 0.1.5 release images are signed with cosign and carry provenance and SBOM attestations. See [Verifying release images](Security-Notes#verifying-release-images).

**Is Sendora GDPR / ISO 27001 compliant?** Software alone cannot be. Sendora offers access reviews, data export and erasure, and compliance documents to help an operator; see [Compliance and privacy](Compliance-and-Privacy).

**How big can uploads be?** The default limit is 2048 MB per share (`SENDORA_MAX_SHARE_SIZE`, in MB; 0 = no limit), within each user's storage quota. Uploads are chunked and resumable.

**Do guests need an account to upload to me?** No. Send an invitation or an open upload link; the share created from their upload belongs to you, and only you get its link.

**Can I translate it?** Yes, without rebuilding: download a language as JSON under Admin → Languages, translate, import. Ready-made files (including Japanese, German, French, Spanish, Italian, Portuguese, Polish, Frisian, Esperanto and a few fun ones) are in [custom-translations](https://github.com/mhenderik/sendora/tree/main/custom-translations).

**Can I use Microsoft 365 / Entra ID accounts?** Yes, single-tenant Entra ID, plus generic OpenID Connect, Google and GitHub.

**Why "vibe coded"?** The maintainer missed features in existing tools and built Sendora with an AI coding assistant. Reviews and contributions from experienced developers are very welcome.
