# Proxya Desktop 1.2.0

## What's new

- **Residential Pro.** An account with Residential Pro traffic gets a Pro card
  in Account and a generator for it: country, city and internet provider from
  the Pro catalogue, the Premium pool and Skip ISP options, one address or
  rotation. Pro connects over SOCKS5 on port 12345, without UDP.
- **City for residential proxies.** The residential generator lists the cities
  of the chosen country, as on proxya.co. Choosing a city turns UDP off, since
  within one city the gateway rarely finds peers that carry UDP. It can be
  turned back on.
- **A steadier form.** The City and Provider rows are there from the start,
  dimmed until a country is chosen, so choosing one no longer shifts the form.
  The country and city lists no longer show "Any" twice.
- **Interface.** A scroll bar appearing in a list or sheet no longer shifts its
  content.

## Downloads

| Platform | Download | Installation guide |
| --- | --- | --- |
| Windows x64 | [![Download the Windows installer](https://img.shields.io/badge/Download-Windows%20installer-0078D4?style=for-the-badge)](https://github.com/ProxyaAnty/Proxya-Desktop/releases/download/v1.2.0/Proxya_1.2.0_x64-setup.exe)<br><sub>`Proxya_1.2.0_x64-setup.exe`</sub> | [Windows guide](https://github.com/ProxyaAnty/Proxya-Desktop/blob/main/docs/windows-installation.md) |
| macOS Apple Silicon | [![Download the macOS disk image](https://img.shields.io/badge/Download-macOS%20.dmg-1d1d1f?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/ProxyaAnty/Proxya-Desktop/releases/download/v1.2.0/Proxya-macos-arm64.dmg)<br><sub>`Proxya-macos-arm64.dmg`, or the [`.tar.gz` archive](https://github.com/ProxyaAnty/Proxya-Desktop/releases/download/v1.2.0/Proxya-macos-arm64.tar.gz)</sub> | [macOS guide](https://github.com/ProxyaAnty/Proxya-Desktop/blob/main/docs/mac-installation.md), [Russian guide](https://github.com/ProxyaAnty/Proxya-Desktop/blob/main/docs/mac-%D1%83%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0.md) |

The Windows installer is not Authenticode signed. The macOS app is ad-hoc
signed and is not notarized. Follow the relevant installation guide if the
operating system blocks the download. Installing over 1.1.0 or 1.0.0 keeps your proxies
and settings.

## Verify your download

Compare the download's SHA-256 with `SHA256SUMS.txt` attached to this release.

Windows PowerShell:

```powershell
Get-FileHash .\Proxya_1.2.0_x64-setup.exe -Algorithm SHA256
```

macOS Terminal:

```bash
shasum -a 256 Proxya-macos-arm64.dmg
```

## Platform limitations

- The kill switch is available on Windows only.
- The macOS build supports Apple Silicon. Intel Macs are not supported.
- IPv6 is disabled by default and requires a proxy with IPv6 support.
- Beside another VPN, use system proxy mode.
