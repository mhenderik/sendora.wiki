Two manifests: a bare minimum to try Sendora, and a hardened production example.

| Manifest | Use |
|---|---|
| [`deploy/kubernetes-minimal.yaml`](https://github.com/mhenderik/sendora/blob/main/deploy/kubernetes-minimal.yaml) | First try: volume, one pod, service, port-forward |
| [`deploy/kubernetes.yaml`](https://github.com/mhenderik/sendora/blob/main/deploy/kubernetes.yaml) | Production starting point: ConfigMap, Secrets, read-only non-root pod, probes, optional Ingress |

Sendora is a **single-instance** application (SQLite): never run more than one replica.

## Minimal (try it)

```sh
(umask 077; set -C; openssl rand 32 > database.key)      # back it up!
kubectl create namespace sendora
kubectl -n sendora create secret generic sendora-db-key --from-file=database.key=./database.key
kubectl apply -f https://raw.githubusercontent.com/mhenderik/sendora/main/deploy/kubernetes-minimal.yaml
kubectl -n sendora rollout status deploy/sendora
kubectl -n sendora logs deploy/sendora | grep "setup code"
kubectl -n sendora port-forward svc/sendora 8080:80
```

Open http://localhost:8080, enter the setup code, create the administrator, then forbid creating a new database:

```sh
kubectl -n sendora set env deploy/sendora SENDORA_DB_INITIALIZE=false
```

The minimal manifest runs a one-time init container as root to give the volume to UID 10001.

## Production

Follow the [Kubernetes guide](https://github.com/mhenderik/sendora/blob/main/docs/kubernetes.md). In short:

1. Create the `sendora-db-key` Secret (and `sendora-secrets` for SMTP and client secrets, mounted as files and used through `_FILE` variables).
2. Put settings in the `sendora-config` ConfigMap (`SENDORA_<SETTING>`); they are read-only in the admin screen.
3. Set `APP_URL` to the public HTTPS address and `SENDORA_TRUSTED_PROXIES` to your Ingress controller's range.
4. Make sure the volume is owned by UID 10001 (or uncomment the `volume-owner` init container on kind, minikube or k3s local-path).
5. Allow `SENDORA_DB_INITIALIZE="true"` only for the very first start; read the setup code from the pod log.
6. Enable the Ingress with TLS and tune body size and timeouts for large uploads and long downloads.

Sign-in with Microsoft Entra ID from the ConfigMap:

```yaml
SENDORA_PROVIDER_ENTRA_TYPE: entra
SENDORA_PROVIDER_ENTRA_TENANT_ID: 00000000-0000-0000-0000-000000000000
SENDORA_PROVIDER_ENTRA_CLIENT_ID: 00000000-0000-0000-0000-000000000000
# secret: SENDORA_PROVIDER_ENTRA_CLIENT_SECRET_FILE from the Secret
# redirect URI to register: https://<host>/api/auth/oidc/config-entra/callback
```
