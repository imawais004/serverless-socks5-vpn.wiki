# Configuration

Deploy scripts read and write `.env` in the repo root (copy `.env.example`). `.env` is git-ignored and holds secrets.

| Variable | Purpose | Default |
|---|---|---|
| `VPN_PROVIDER` | `gcp` or `azure` | `gcp` |
| `CHISEL_AUTH` | `user:password`; `AUTO_GENERATE` makes deploy create one | `AUTO_GENERATE` |
| `GCP_PROJECT_ID`, `GCP_REGION`, `SERVICE_NAME` | Cloud Run settings | `us-east1`, `serverless-socks5-vpn` |
| `CLOUD_RUN_URL` | Written by deploy | |
| `AZURE_RESOURCE_GROUP`, `AZURE_LOCATION`, `AZURE_ENV_NAME`, `AZURE_APP_NAME` | Azure settings | `serverless-vpn-rg`, `uaenorth`, `serverless-vpn-env`, `serverless-socks5-vpn` |
| `CONTAINER_IMAGE` | Image Azure pulls | `ghcr.io/imawais004/serverless-socks5-vpn:latest` |
| `AZURE_APP_URL` | Written by deploy | |
| `LOCAL_HOST`, `LOCAL_PORT` | Local proxy bind address | `127.0.0.1`, `1080` |

If you fork, set `CONTAINER_IMAGE` to your own GHCR image.

## Client flags (`client/index.js`)
`--url`, `--provider`, `--auth`, `--host`, `--port`. The `connect` scripts pass these for you (`-Provider`, `-LocalHost` in PowerShell; `--provider`, `--host`, `--port`, `--url` in Bash).

## Server environment
- `PORT` (default `8080`)
- `VPN_AUTH` (or `CHISEL_AUTH`): required; the server exits without it.
