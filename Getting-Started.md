# Getting Started

## Prerequisites
- Node.js 22+ (built-in `WebSocket`)
- Azure: Azure CLI (`az`) and an account
- GCP: Google Cloud SDK (`gcloud`) and a project with billing enabled

## Azure (recommended)
1. Publish the image to GHCR (push to `main` or run **Publish Server Container Image (GHCR)**), then set the package visibility to **Public**.
2. Deploy and connect:
```powershell
az login
.\scripts\deploy-azure.ps1 -Location "uaenorth"
.\scripts\connect.ps1 -Provider azure
```
Linux/macOS: `./scripts/deploy-azure.sh`, `./scripts/connect.sh --provider azure`.

## Google Cloud Run
```powershell
gcloud auth login
.\scripts\deploy.ps1 -ProjectId "YOUR_GCP_PROJECT_ID" -Region "us-east1"
.\scripts\connect.ps1 -Provider gcp
```

## Verify
```powershell
.\scripts\test-proxy.ps1
curl.exe --socks5-hostname 127.0.0.1:1080 https://ipinfo.io/json
curl.exe -x http://127.0.0.1:1080 https://ipinfo.io/json
```
The returned IP should be the cloud region's, not yours.
