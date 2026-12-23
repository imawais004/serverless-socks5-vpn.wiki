# Deployment Guide

## Azure Container Apps
`deploy-azure` runs four steps: register providers, create the resource group and environment, create or update the container app, then fetch the FQDN and save it to `.env`.
- 0.25 vCPU, 0.5Gi, min replicas 0, max 2
- Auth is stored as a secret (`vpn-auth`) and exposed as `VPN_AUTH`
- `--logs-destination none` avoids a billable Log Analytics workspace
- Image comes from public GHCR, avoiding a paid Azure Container Registry

Re-running the script updates the existing app and rotates the secret.

## Google Cloud Run
`deploy.ps1` / `deploy.sh` build and deploy the container to Cloud Run (0.25 vCPU, 256Mi, scale to zero) and save `CLOUD_RUN_URL`.

## GHCR image
`.github/workflows/publish-image.yml` builds the `Dockerfile` and pushes `ghcr.io/<owner>/serverless-socks5-vpn`. Make the package public so Azure can pull it anonymously.

## Teardown
```powershell
az group delete --name serverless-vpn-rg --yes --no-wait
gcloud run services delete serverless-socks5-vpn --region=us-east1
```
