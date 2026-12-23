# Troubleshooting

| Symptom | Fix |
|---|---|
| `AZURE_APP_URL is not set` / `CLOUD_RUN_URL is not set` | Run the deploy script first, or pass `--url` |
| Node errors about `WebSocket` | Upgrade to Node.js 22+ |
| Azure cannot pull the image | Set the GHCR package to Public; check `CONTAINER_IMAGE` |
| Server exits at startup | `VPN_AUTH` is missing from the container env |
| Auth rejected | Client and server secrets differ. Redeploy so `.env` and the secret match |
| First connection is slow | Cold start from zero replicas; wait a few seconds |
| Websites leak your real DNS | Use `socks5h://` / "Proxy DNS" so names resolve remotely |
| Phone cannot connect | Start client with `0.0.0.0`, allow Node through the Windows firewall, same Wi-Fi |
| Unexpected charges | Confirm `--logs-destination none`, no ACR, and egress within free tier |
