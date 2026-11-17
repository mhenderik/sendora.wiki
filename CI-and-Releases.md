How continuous integration and image releases work for Sendora, how versions and the changelog are managed, and the checklist for cutting a release.

See also: [Testing](Testing), [Development-Setup](Development-Setup), [Installation-Docker](Installation-Docker), [Installation-Docker-Compose](Installation-Docker-Compose), [Installation-Kubernetes](Installation-Kubernetes).

## Workflows at a glance

| Workflow | File | Trigger | Result |
|---|---|---|---|
| CI | [`.github/workflows/ci.yml`](https://github.com/mhenderik/sendora/blob/main/.github/workflows/ci.yml) | push to `main`, every pull request | tests + test image build, nothing published |
| Release image | [`.github/workflows/release.yml`](https://github.com/mhenderik/sendora/blob/main/.github/workflows/release.yml) | push of a tag `v*.*.*`, or manual run with a version | multi-arch image on `ghcr.io/mhenderik/sendora` |

Both run with minimal token permissions (`contents: read`; release adds `packages: write`). No personal secrets are used; the registry login uses the workflow's own `GITHUB_TOKEN`.

## CI (`ci.yml`)

Three jobs, in sequence:

```
web  ──►  go  ──►  image
  └──────────────────┘ (image needs web and go)
```

### Job `web`

1. `actions/setup-node@v4` with Node 22 and npm cache keyed on `web/package-lock.json`.
2. `npm --prefix web ci`
3. `node --test web/src/*.test.mjs` (includes the translation checks, see [Internationalisation](Internationalisation)).
4. `npm --prefix web run build`
5. Uploads `web/dist` as artifact `web-dist` (kept 1 day).

### Job `go`

1. Downloads `web-dist` into `web/dist`, so `//go:embed all:web/dist` in `main.go` compiles.
2. Builds the **SQLCipher toolchain image** from the Dockerfile's `sqlcipher` stage:

   ```sh
   docker build --target sqlcipher -t sendora-sqlcipher .
   ```

   That stage (`golang:1.26-bookworm`) downloads SQLCipher v4.20.0 from GitHub, verifies its SHA-256, builds `libsqlcipher.so.0` with `SQLITE_HAS_CODEC`, installs a `sqlcipher.pc` for `pkg-config` and checks `PRAGMA cipher_version` starts with `4.20.0`. See the [`Dockerfile`](https://github.com/mhenderik/sendora/blob/main/Dockerfile). Tests therefore run against exactly the engine that ships in the image.
3. Runs vet and tests inside that image **as the runner's user, not root**:

   ```sh
   docker run --rm --user "$(id -u):$(id -g)" -v "$PWD":/src -w /src \
     -e CGO_ENABLED=1 -e HOME=/tmp -e GOCACHE=/tmp/gocache -e GOMODCACHE=/tmp/gomod -e GOFLAGS=-buildvcs=false \
     sendora-sqlcipher sh -c 'go vet ./... && go test -race -count=1 -timeout 40m ./...'
   ```

   - Non-root, because some tests rely on file permissions being enforced (as root `TestImportApplyWithoutLocalPasswordAndBackupFailure` would skip; see [Testing](Testing#tests-skipped-as-root)).
   - `HOME`, `GOCACHE`, `GOMODCACHE` point to `/tmp` because the non-root user has no writable home in the image.
   - `-buildvcs=false` turns off Go's VCS stamping, which would otherwise need a working `git` view of the bind-mounted checkout inside the container.
   - `-timeout 40m`: the `-race` run of `internal/app` exceeds Go's default 10-minute limit (commit "CI: raise the Go test timeout").

### Job `image`

`docker build -t sendora:ci .`: proves the full multi-stage Dockerfile still builds. The image is not pushed and not tested further.

CI does **not** run `node web/scripts/i18n-keys.mjs --check` separately; the same check is part of `i18n.test.mjs`.

## Release image (`release.yml`)

Trigger:

```yaml
on:
  push:
    tags: ["v*.*.*"]
  workflow_dispatch:
    inputs:
      version: { description: "Version to build (without v), e.g. 0.1.2", required: true }
```

Steps:

1. **Version**: the manual input, otherwise the tag name without the leading `v` (`${GITHUB_REF_NAME#v}`).
2. QEMU + Buildx for cross-building.
3. Login to `ghcr.io` with `github.actor` / `GITHUB_TOKEN`.
4. `docker/metadata-action@v5` creates the tags for `ghcr.io/${{ github.repository }}`:

   | Tag | Example for `v0.1.2` |
   |---|---|
   | `type=semver,pattern={{version}}` | `0.1.2` |
   | `type=semver,pattern={{major}}.{{minor}}` | `0.1` |
   | `type=raw,value=latest,enable=...` | `latest` (only on a tag push) |

5. `docker/build-push-action@v6`:
   - `platforms: linux/amd64,linux/arm64` (one manifest list);
   - `build-args: VERSION=<version>` → `-ldflags "-X main.version=..."` in the Dockerfile `build` stage;
   - `provenance: true` and `sbom: true`: BuildKit attaches a SLSA provenance attestation and an SBOM to the image index.

Things to know:

- The release workflow does **not** run the tests. It relies on CI having passed on the tagged commit.
- `latest` only moves on a tag push; a manual rebuild of an older version does not touch it.
- A manual run checks out exactly the tag `v<version>` of the version you enter.
- **Package visibility**: the workflow cannot set it. A new package on ghcr.io is private until it is set to public under the package settings on GitHub (also described in [Kubernetes deployment](Kubernetes-Deployment)). This was a one-time step for `ghcr.io/mhenderik/sendora`; check it again if the package is ever recreated.
- Verify attestations with `docker buildx imagetools inspect ghcr.io/mhenderik/sendora:<version> --format '{{json .Provenance}}'` (and `.SBOM`).

## Versioning

- [Semantic versioning](https://semver.org): `MAJOR.MINOR.PATCH`, tags `vX.Y.Z`.
- **Numbering was restarted at 0.1.2** (2026-11-17). The first releases were tagged `v0.9.0` and `v0.9.1`; those tags were renamed to `old/v0.9.0` and `old/v0.9.1`, and the images `ghcr.io/mhenderik/sendora:0.9.0` / `:0.9.1` stay in the registry. Anyone who pinned a `0.9.x` image has to move to a `0.1.x` tag by hand, because `0.1.2` is a lower number than `0.9.1`. The data is compatible, apart from the file encryption described in [Upgrades and backups](Upgrades-and-Backups#upgrading-from-09x-to-012).
- **0.1.2**: encryption of shared files at rest, administrators can no longer see other users' shares, and a new floating interface with a folder tree for uploads.
- While on 0.x: new features or behaviour changes → minor (`0.2.0`); fixes only → patch (`0.1.3`). Changes that require operator action (new required variable, offline migration) must be called out in the changelog.
- Database migrations are additive only (`CONTRIBUTING.md`), so upgrades within the same major version must not need manual database work. See [Data-Model-and-Migrations](Data-Model-and-Migrations).
- The version string appears in:

  | Place | Value |
  |---|---|
  | `main.go` | `var version = "dev"` (local builds) |
  | `Dockerfile` | `ARG VERSION=0.1.2` (default for local `docker build`) |
  | release workflow | from the tag |
  | `deploy/kubernetes.yaml`, `deploy/kubernetes-minimal.yaml` | `image: ghcr.io/mhenderik/sendora:0.1.2` |
  | `deploy/compose/.env.example` | `SENDORA_VERSION=0.1.2` |
  | `docs/quickstart-docker.md`, `docs/quickstart-kubernetes.md` and the wiki installation pages | example image tags |

  The running version is shown under Admin → Statistics (`system.version` in `views/admin/Stats.vue`); the changelog notes it is hidden from public endpoints.

## CHANGELOG conventions

[`CHANGELOG.md`](https://github.com/mhenderik/sendora/blob/main/CHANGELOG.md):

- Newest first. Work in progress goes under `## Unreleased`.
- A release heading is `## X.Y.Z (YYYY-MM-DD)`.
- Sub-sections as used in earlier releases: `### Features`, `### Security`, `### Known limitations`; small entries under `Unreleased` are plain bullets, fixes start with `Fixed:`.
- Write for operators: what changed for them, not which file changed. Mention new environment variables, changed defaults and required manual steps.
- No personal data, real hostnames or credentials.

## Release checklist

1. **Main is green**: last CI run on `main` passed (web, go, image).
2. **Local checks** (optional but recommended): `node --test web/src/*.test.mjs`, `go vet ./...`, `go test -race -count=1 -timeout 40m ./...` in the toolchain container.
3. **Manual checks** from [Testing](Testing#manual-and-black-box-checks-before-a-release) for the areas the release touches.
4. **Changelog**: rename `## Unreleased` to `## X.Y.Z (YYYY-MM-DD)`, add a fresh empty `## Unreleased` above it, review the entries.
5. **Version references**: update `ARG VERSION` in the `Dockerfile`, image tags in `deploy/kubernetes.yaml` and `deploy/kubernetes-minimal.yaml`, `SENDORA_VERSION` in `deploy/compose/.env.example`, and the examples in `docs/quickstart-docker.md` and [Kubernetes deployment](Kubernetes-Deployment). Commit ("Release X.Y.Z") and let CI pass.
6. **Tag and push**:

   ```sh
   git tag -a vX.Y.Z -m "Sendora X.Y.Z"
   git push origin vX.Y.Z
   ```

7. **Watch the "Release image" run** in GitHub Actions.
8. **Verify the image** from a machine that is not logged in to ghcr.io (proves the package is public):

   ```sh
   docker pull ghcr.io/mhenderik/sendora:X.Y.Z
   docker buildx imagetools inspect ghcr.io/mhenderik/sendora:X.Y.Z   # amd64 + arm64 present
   docker run --rm --entrypoint /usr/local/bin/sendora-db ghcr.io/mhenderik/sendora:X.Y.Z 2>&1 | head -1   # prints the usage line: tool present
   ```

   Then run one quick start against the pulled image (Docker, `deploy/compose/`, `deploy/kubernetes-minimal.yaml`) and check the version under Admin → Statistics.
9. **GitHub release**: create a release for the tag with the changelog section as text.
10. **Examples**: confirm the Compose and Kubernetes examples and the wiki pages [Installation-Docker-Compose](Installation-Docker-Compose) and [Installation-Kubernetes](Installation-Kubernetes) name the new version.

Note: `deploy/compose/.env.example` is matched by the root `.gitignore` pattern `.env.*` and is currently **not tracked** in git, although `deploy/compose/README.md` tells users to `cp .env.example .env`. Until the ignore rule is fixed (for example `!deploy/compose/.env.example`) step 5 cannot reach users for that file.
