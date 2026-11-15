Build the frontend and the Go binary yourself, for development or for platforms without the container image.

## Requirements

- Go (version in `go.mod`), Node 22, CGO
- Official **SQLCipher 4.20.0** with `pkg-config` (the [Dockerfile](https://github.com/mhenderik/sendora/blob/main/Dockerfile) shows how to build it)

## Build and run

```sh
git clone https://github.com/mhenderik/sendora.git && cd sendora
export CGO_ENABLED=1
npm --prefix web ci
npm --prefix web run build          # the binary embeds web/dist
go build -trimpath -o sendora .
go build -trimpath -o sendora-db ./cmd/sendora-db

mkdir -p "$HOME/.config/sendora" && chmod 700 "$HOME/.config/sendora"
./sendora-db keygen -key-file "$HOME/.config/sendora/database.key"   # once; back it up
export SENDORA_DB_KEY_FILE="$HOME/.config/sendora/database.key"
DATA_DIR="$PWD/data" SENDORA_DB_INITIALIZE=true ./sendora
```

The terminal prints `first-run setup code: XXXX-XXXX-XXXX`; open http://127.0.0.1:8080, enter it and create the administrator. Restart later without `SENDORA_DB_INITIALIZE`.

Building the image yourself: `docker build --build-arg VERSION=0.9.0 -t sendora:local .`

For development (Vite dev server, tests): [Development setup](Development-Setup).
