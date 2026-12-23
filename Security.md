# Security

- Transport is TLS 1.3 (`wss://`) terminated by the cloud platform.
- The shared secret is checked with a SHA-256 constant-time comparison. Use a long random value (`AUTO_GENERATE`).
- Never commit `.env`; it is git-ignored. Rotate by re-running the deploy script.
- Anyone with the URL and secret can use your server and your free-tier quota.
- LAN mode (`0.0.0.0`) has no local auth. Use only on networks you trust.
- This is a personal proxy, not an anonymity tool. The cloud provider can see destination traffic metadata.

Report vulnerabilities as described in `SECURITY.md` in the repository.
