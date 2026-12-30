# Changelog

## 1.3.0

- Games, calls and other UDP traffic. Applications now share a few UDP
  connections to the proxy instead of opening one for every socket. In our test
  a program with 250 sockets added 232 connections in 1.2.0 and 2 in 1.3.0,
  and half of the answers arrived within about 70 ms instead of 267 ms.
- Direct connections between players and callers. A socket keeps the same
  external port for all its peers, and several STUN servers can be asked from
  one socket. In 1.2.0 only the first of them answered.
- Masking chooses the method itself. The app tries several ways of splitting
  the handshake and the site name, and remembers what worked for each site.
  Sites that do not accept split data, such as rambler.ru, now open with masking
  on.
- Networks that silence proxies. If a proxy does not answer the first check,
  the app asks it again through masking before reporting a failure.
- Connect button. The ring and the icon light up smoothly, at the frame rate
  of the display.
- DNS. The default option is now called Proxy DNS. It works as before.

## 1.2.0

- Residential Pro: a Pro card in Account and a generator with country, city
  and internet provider from the Pro catalogue, the Premium pool and Skip ISP
  options, and one address or rotation (SOCKS5, port 12345, no UDP).
- The residential generator offers the cities of the chosen country. Choosing
  a city turns UDP off, which can be turned back on.
- The City and Provider rows are shown from the start, dimmed until a country
  is chosen, so the form no longer shifts. "Any" no longer appears twice in
  the country and city lists.
- A scroll bar appearing in a list or sheet no longer shifts its content.

## 1.1.0

- Masking now also splits the site name inside the stream (the TLS server name,
  or the HTTP `Host` header), and splits the proxy handshake at a random point
  inside the address with a random 10–30 ms pause.
- The proxy handshake is sent in one go: connections through a masked proxy
  open about 0.4 s faster. Proxies that need the step-by-step exchange are
  detected automatically.
- System proxy mode works beside another VPN: direct connections resolve names
  through the system resolver instead of timing out.
- On Windows, tunnel mode checks whether another VPN takes the traffic and, if
  so, disconnects with an explanation and releases the kill switch.
- Removed the "Russian sites direct" routing option.
- "No DNS" is renamed "Resolved by the proxy" and remains the default.
- Notifications, error messages, the tray menu and the Google sign-in page
  follow the interface language.
- The app list refreshes while it is open, so newly started apps appear on
  their own.
- The proxy actions menu is no longer clipped by the proxy list. Radio buttons
  and short error messages are centred.
- Build machine paths are no longer embedded in the binaries.
- macOS: a disk image (`.dmg`) is published alongside the archive.

## 1.0.0

Initial public release of Proxya Desktop for Windows x64 and macOS Apple Silicon.

- Added TUN tunneling for TCP and supported UDP/QUIC traffic.
- Added system proxy mode for compatible applications.
- Added split tunneling by application, website, IP address and local network.
- Added residential SOCKS5 proxy generation with country selection, a sticky
  IP or rotation, and optional UDP support.
- Added Proxya account sign-in by password or Google, with access to active
  datacenter, ISP and mobile orders and the residential traffic balance.
- Added proxy authentication, UDP relay and exit location checks.
- Added DNS over HTTPS and optional proxy handshake masking.
- Added a Windows kill switch using Windows Filtering Platform.
- Added DNS configuration and restoration for tunnel mode on macOS.
- Added English, Russian and Chinese interface languages.
