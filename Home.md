**Sendora** is a self-hosted, open-source file-sharing application: a Go backend with an SQLCipher-encrypted database and a Vue 3 frontend, shipped as one executable and as a container image.

![Share in grid view](https://raw.githubusercontent.com/mhenderik/sendora/main/docs/screenshots/share-gallery.png)

> Sendora is **vibe coded**: written with an AI coding assistant for a maintainer who is not a software developer, with automated tests but **no independent review or penetration test**. Read [Security notes](Security-Notes) before exposing it to the internet.

## Install

| Way | Page |
|---|---|
| One `docker run` command (try it locally) | [Installation: Docker](Installation-Docker) |
| Docker Compose, optionally with automatic HTTPS | [Installation: Docker Compose](Installation-Docker-Compose) · [Docker deployment in depth](Docker-Deployment) |
| Kubernetes: minimal try-out | [Installation: Kubernetes](Installation-Kubernetes) |
| Kubernetes: production | [Kubernetes deployment](Kubernetes-Deployment) |
| Build from source | [Installation: From source](Installation-From-Source) |

## Run and administer

- [Configuration](Configuration): every server variable and setting, ConfigMap and secrets
- [Hardening guide](Hardening-Guide): secure production setup for Docker and Kubernetes
- [Accounts and authentication](Accounts-and-Authentication): users, two-step verification, Microsoft Entra ID and other providers
- [Sharing and transfers](Sharing-and-Transfers): shares, guest uploads, limits and integrity
- [Email and notifications](Email-and-Notifications): SMTP, templates, mail languages
- [Translations](Translations): interface and mail languages, ready-made files
- [Upgrades and backups](Upgrades-and-Backups) · [Encryption](Encryption) · [Security notes](Security-Notes) · [Troubleshooting](Troubleshooting) · [FAQ](FAQ) · [Screenshots](Screenshots)

## Develop

Start with [Development setup](Development-Setup) and [Architecture](Architecture), then:

- Backend: [Code layout](Code-Layout) · [Request flow](Request-Flow) · [Authentication internals](Authentication-Internals) · [Data model and migrations](Data-Model-and-Migrations) · [Files, uploads and downloads](Files-Uploads-and-Downloads) · [Mail and background jobs](Mail-and-Background-Jobs) · [Configuration loader](Configuration-Loader)
- Frontend and tooling: [Frontend architecture](Frontend-Architecture) · [Internationalisation](Internationalisation) · [Testing](Testing) · [CI and releases](CI-and-Releases)
- Recipes: [How to extend](How-To-Extend)

## Features at a glance

- Resumable uploads of files and folders, readable share links, QR codes, previews and a gallery view
- Passwords, expiry and download limits per share; editing existing shares
- Reverse shares: let guests upload to you through an invitation or open link
- Local accounts with quotas, two-step verification (authenticator app, passkeys, security keys)
- Sign-in with Microsoft Entra ID, OpenID Connect, Google and GitHub
- Encrypted database (SQLCipher) with an external key, verified backups
- Admin screens for users, settings, branding, themes, email templates, languages, security and an activity log
- Every setting configurable through environment variables or a Kubernetes ConfigMap
- Interface and emails translatable through JSON files ([examples](https://github.com/mhenderik/sendora/tree/main/custom-translations))

This wiki is the complete documentation; the repository keeps only short quick starts and a settings table.
