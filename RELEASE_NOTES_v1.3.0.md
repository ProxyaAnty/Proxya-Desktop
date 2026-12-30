# Proxya Desktop 1.3.0

## What's new

- **Games, calls and other UDP traffic.** Applications now share a few UDP
  connections to the proxy instead of opening one for every socket. In our test
  a program with 250 sockets added 232 connections in 1.2.0 and 2 in 1.3.0,
  and half of the answers arrived within about 70 ms instead of 267 ms.
- **Direct connections between players and callers.** A socket keeps the same
  external port for all its peers, and several STUN servers can be asked from
  one socket. In 1.2.0 only the first of them answered.
- **Masking chooses the method itself.** The app tries several ways of splitting
  the handshake and the site name, and remembers what worked for each site.
  Sites that do not accept split data, such as rambler.ru, now open with masking
  on.
- **Networks that silence proxies.** If a proxy does not answer the first check,
  the app asks it again through masking before reporting a failure.
- **Connect button.** The ring and the icon light up smoothly, at the frame rate
  of the display.
- **DNS.** The default option is now called Proxy DNS. It works as before.

## Downloads

| Platform | Download | Installation guide |
| --- | --- | --- |
| Windows x64 | [![Download the Windows installer](https://img.shields.io/badge/Download-Windows%20installer-0078D4?style=for-the-badge)](https://github.com/ProxyaAnty/Proxya-Desktop/releases/download/v1.3.0/Proxya_1.3.0_x64-setup.exe)<br><sub>`Proxya_1.3.0_x64-setup.exe`</sub> | [Windows guide](https://github.com/ProxyaAnty/Proxya-Desktop/blob/main/docs/windows-installation.md) |
| macOS | [![Download on the Mac App Store](https://img.shields.io/badge/Download%20on%20the-Mac%20App%20Store-1d1d1f?style=for-the-badge&logo=apple&logoColor=white)](https://apps.apple.com/us/app/proxya-socks5-http-utility/id6826141205?platform=mac) | Installed from the Mac App Store |

The Windows installer is not Authenticode signed. Follow the Windows guide if
the operating system blocks the download. Installing over an earlier
version keeps your proxies and settings.

## Verify your download

Compare the download's SHA-256 with `SHA256SUMS.txt` attached to this release.

Windows PowerShell:

```powershell
Get-FileHash .\Proxya_1.3.0_x64-setup.exe -Algorithm SHA256
```

## Platform limitations

- UDP requires tunnel mode and a SOCKS5 proxy that supports it. HTTP proxies and
  Residential Pro do not carry UDP.
- IPv6 is disabled by default and requires a proxy with IPv6 support.
- Beside another VPN, use system proxy mode.
