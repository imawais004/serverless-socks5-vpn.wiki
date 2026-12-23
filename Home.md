# Serverless SOCKS5 VPN Wiki

A scale-to-zero SOCKS5 + HTTP proxy that runs on Azure Container Apps or Google Cloud Run. A local Node.js client tunnels traffic to it over a single WebSocket (`wss://`).

## Pages
- [[Architecture]]: how the client, server and tunnel fit together
- [[Getting Started]]: prerequisites, deploy and connect
- [[Configuration]]: `.env` variables and client flags
- [[Deployment Guide]]: Azure and GCP details, GHCR image, teardown
- [[Usage Guide]]: phones, browsers, Firefox, CLI tools
- [[Security]]: auth model and hardening notes
- [[Troubleshooting]]: common problems
- [[Contributing]]

## At a glance
| | Azure Container Apps | Google Cloud Run |
|---|---|---|
| Free compute | 200 hrs/mo | 200 hrs/mo |
| Free egress | 100 GB/mo global | 1 GiB/mo North America |
| Deploy | `scripts/deploy-azure.ps1` | `scripts/deploy.ps1` |
