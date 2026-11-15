The quickest way to try Sendora: one container with the published image, reachable on this machine only.

**Image:** `ghcr.io/mhenderik/sendora` (amd64 and arm64). Pin a version such as `0.9.1`; see the [releases](https://github.com/mhenderik/sendora/releases).

## 1. Folder and database key

```sh
mkdir sendora && cd sendora
mkdir data
(umask 077; set -C; openssl rand 32 > database.key)
```

The key is exactly 32 random bytes and encrypts the database. **Copy it to a safe place now** (password manager, offline storage). Without it the data is unreadable, and it cannot be regenerated.

On **Linux** the container runs as UID/GID 10001:

```sh
sudo chown 10001:10001 data && sudo chmod 700 data
sudo chown root:10001 database.key && sudo chmod 0440 database.key
```

Docker Desktop (macOS, Windows) handles ownership itself.

## 2. First start

```sh
docker run -d --name sendora -p 127.0.0.1:8080:8080 \
  -v "$PWD/data:/data" \
  -v "$PWD/database.key:/run/secrets/database.key:ro" \
  -e SENDORA_DB_KEY_FILE=/run/secrets/database.key \
  -e SENDORA_DB_INITIALIZE=true \
  -e APP_URL=http://localhost:8080 \
  ghcr.io/mhenderik/sendora:0.9.1
docker logs sendora | grep "setup code"
```

Open http://localhost:8080, enter the **one-time setup code** from the log and create the administrator account.

## 3. Normal starts

`SENDORA_DB_INITIALIZE=true` only allows creating a new database. Recreate the container without it:

```sh
docker rm -f sendora
docker run -d --name sendora --restart unless-stopped -p 127.0.0.1:8080:8080 \
  -v "$PWD/data:/data" -v "$PWD/database.key:/run/secrets/database.key:ro" \
  -e SENDORA_DB_KEY_FILE=/run/secrets/database.key -e APP_URL=http://localhost:8080 \
  ghcr.io/mhenderik/sendora:0.9.1
```

Add settings as `-e SENDORA_<SETTING>=value` ([Configuration](Configuration)). For anything beyond a local test, use [Docker Compose](Installation-Docker-Compose) with HTTPS.
