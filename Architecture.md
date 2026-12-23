# Architecture

```
Browsers / CLI / phones
        |  127.0.0.1:1080 (SOCKS5 or HTTP CONNECT, auto-detected)
        v
Local client  (client/index.js, Node 22+, no npm deps)
        |  one multiplexed WSS connection, shared-secret auth
        v
Server  (server/index.js, container on Azure/GCP, port 8080)
        |  outbound TCP + remote DNS
        v
Internet
```

## Why WebSocket?
Serverless container platforms only accept HTTP/HTTPS ingress, so raw TCP/SOCKS cannot be exposed. The client accepts SOCKS5/HTTP locally and multiplexes every stream over one WebSocket.

## Components
- **Client** (`client/index.js`): uses only Node built-ins (`net`, `dns`, global `WebSocket`), so there is no unsigned binary (Windows 11 Smart App Control safe). Shows a live dashboard of devices, streams, uptime and egress.
- **Server** (`server/index.js`): requires `VPN_AUTH` (or legacy `CHISEL_AUTH`). Compares credentials with a SHA-256 constant-time check, opens outbound TCP connections for each stream, and applies backpressure at 4 MiB buffered per WebSocket.
- **Scripts** (`scripts/`): `deploy*`, `connect*`, `test-proxy.ps1`, each in PowerShell and/or Bash.
- **CI** (`.github/workflows/`): `ci.yml` and `publish-image.yml` (publishes the image to GHCR).

## Scale to zero
Min replicas is 0, so you pay nothing idle. The container starts on the first connection and stops after disconnect.
