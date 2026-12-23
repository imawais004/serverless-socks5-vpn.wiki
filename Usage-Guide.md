# Usage Guide

Proxy address: `127.0.0.1:1080` (SOCKS5 and HTTP on the same port).

## Phones on home Wi-Fi
Run `.\scripts\connect.ps1 -Provider azure -LocalHost "0.0.0.0"`. It prints the LAN address.
- **Android:** Wi-Fi, edit network, Proxy: Manual, host = PC LAN IP, port `1080`.
- **iPhone:** Wi-Fi, (i), Configure Proxy, Manual, server = PC LAN IP, port `1080`.

Turn the phone proxy off when you stop the client. Binding to `0.0.0.0` exposes the proxy to your LAN, so use trusted networks only.

## Edge / Chrome
Use Proxy SwitchyOmega (ZeroOmega) with a SOCKS5 profile, or launch an isolated window:
```powershell
& "C:\Program Files\Google\Chrome\Application\chrome.exe" --proxy-server="socks5://127.0.0.1:1080" --host-resolver-rules="MAP * ~NOTFOUND , EXCLUDE 127.0.0.1" --user-data-dir="$env:TEMP\chrome-vpn"
```

## Firefox
Settings, Network Settings, Manual proxy: SOCKS Host `127.0.0.1`, port `1080`, SOCKS v5, tick **Proxy DNS when using SOCKS v5**.

## CLI
```powershell
git -c http.proxy=socks5h://127.0.0.1:1080 clone https://github.com/user/repo.git
curl.exe --socks5-hostname 127.0.0.1:1080 https://ipinfo.io/json
```
