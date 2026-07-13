# Garage (shared S3)

Local self-hosted S3 — [Deuxfleurs Garage](https://garagehq.deuxfleurs.fr/)
v2.3.0, single node, run via Docker Compose. Consumed by app projects
(e.g. procurement file uploads via medialibrary) over the `garage_default`
network — the same pattern as the sibling `mysql`, `mailpit` and `redis` repos.

## Setup

```bash
cp .env.example .env    # then fill both secrets: openssl rand -hex 32
docker compose up -d    # garage + one-shot garage-init sidecar
docker compose logs garage-init   # prints the generated S3 credentials
```

`garage-init` is idempotent: it assigns the single-node layout, creates the
bucket + access key, grants read/write/owner, and persists the generated
credentials to `s3-credentials.env` (gitignored). Re-runs no-op.

- Layout is assigned with capacity `1G` (hardcoded in `init/setup.sh`). This is
  a placement *weight*, not a storage quota — irrelevant on a single node;
  only matters relative to other nodes if the cluster ever grows.
- `init/setup.sh` is bind-mounted into the sidecar, so edits take effect on
  the next run without a rebuild (`docker compose build` only after
  `init/Dockerfile` changes).

| Variable | Default | Description |
|---|---|---|
| `GARAGE_RPC_SECRET` | — (required) | RPC shared secret, hex-32 |
| `GARAGE_ADMIN_TOKEN` | — (required) | Admin API bearer token, hex-32 |
| `S3_BUCKET` | `procurement` | Bucket the sidecar creates |
| `S3_KEY_NAME` | `procurement-app` | Access-key name the sidecar creates |
| `FORWARD_S3_PORT` | `3900` | Host port → S3 API |
| `FORWARD_ADMIN_PORT` | `3903` | Host loopback port → admin API |

## Up / Down

```bash
docker compose up -d     # start (creates network garage_default)
docker compose down      # stop, keep data
docker compose down -v   # stop AND wipe meta+data volumes (bucket, key, files)
```

After `down -v`, the next `up -d` re-inits from scratch — a NEW access key
id/secret is generated; re-copy `s3-credentials.env` into consumers.

## Rotate credentials

Rotate the access key without touching bucket data:

```bash
docker compose exec garage /garage -c /etc/garage.toml key delete --yes procurement-app
docker compose run --rm garage-init   # recreates the key, rewrites s3-credentials.env
```

Then re-copy `s3-credentials.env` into consumers. To rotate
`GARAGE_RPC_SECRET` / `GARAGE_ADMIN_TOKEN`, edit `.env` and
`docker compose up -d` (containers are recreated; data unaffected).

## Connect

Credentials: `s3-credentials.env` (written by `garage-init`; owned by root
since the sidecar runs as root — readable by all, `sudo` to edit/delete).
Variables it contains:

| Variable | Value |
|---|---|
| `S3_ACCESS_KEY_ID` | generated access key id |
| `S3_SECRET_ACCESS_KEY` | generated secret key |
| `S3_BUCKET` | bucket name (default `procurement`) |
| `S3_REGION` | `garage` |
| `S3_ENDPOINT_IN_NETWORK` | `http://garage:3900` |
| `S3_ENDPOINT_HOST` | `http://localhost:3900` |
| `S3_USE_PATH_STYLE_ENDPOINT` | `true` |

| | endpoint |
|---|---|
| From the host | `http://localhost:3900` |
| From another compose project | join external network `garage_default`, use `http://garage:3900` |

- Region: `garage` · **path-style required** (Laravel: `use_path_style_endpoint => true`).
- Admin API: `http://127.0.0.1:3903` (bearer `GARAGE_ADMIN_TOKEN`); health: `GET /health`.

Laravel consumer — disk in `config/filesystems.php` (env vars copied from
`s3-credentials.env`; use `S3_ENDPOINT_HOST` when running via `php artisan serve`):

```php
'garage' => [
    'driver' => 's3',
    'key' => env('S3_ACCESS_KEY_ID'),
    'secret' => env('S3_SECRET_ACCESS_KEY'),
    'region' => env('S3_REGION', 'garage'),
    'bucket' => env('S3_BUCKET'),
    'endpoint' => env('S3_ENDPOINT_IN_NETWORK'),
    'use_path_style_endpoint' => true,
    'throw' => true,
],
```

```yaml
networks:
  garage_default:
    external: true
```

Smoke test (curl ≥ 7.75, or any S3 client in path-style mode):

```bash
set -a; . ./s3-credentials.env; set +a
curl -sfS --aws-sigv4 "aws:amz:garage:s3" \
  --user "${S3_ACCESS_KEY_ID}:${S3_SECRET_ACCESS_KEY}" \
  -X PUT --data-binary @README.md \
  "http://localhost:3900/${S3_BUCKET}/smoke-test.txt"
```

## Admin CLI

```bash
docker compose exec garage /garage -c /etc/garage.toml status
docker compose exec garage /garage -c /etc/garage.toml bucket list
docker compose exec garage /garage -c /etc/garage.toml key list
```

Data persists in the `garage_meta` / `garage_data` volumes across `up`/`down`
(unless `-v`).
