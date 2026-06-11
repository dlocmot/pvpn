# pvpn

A terminal UI for [ProtonVPN](https://protonvpn.com) on Linux, built with Python and curses. No external dependencies.

```
╭──────────────────────────────────────────────────────────╮
│                      Menu principal                      │
│                                                          │
│  ▸  Conectar                                             │
│     Configuracion                                        │
│     Cuenta e info                                        │
│     Salir                                                │
│                                                          │
│                                                          │
╰──────────────────────────────────────────────────────────╯
  ↑↓  Enter=seleccionar  q=salir
```

## Features

- Connect to fastest, by country, by city, by server ID, P2P, Secure Core, Tor, or random
- Searchable country and city pickers with live filtering
- Full settings panel: NetShield, Kill Switch, Port Forwarding, VPN Accelerator, NAT, IPv6
- Animated spinner while connecting
- Live status bar with server, protocol and load
- Background status refresh every 8 seconds
- Zero external dependencies — pure Python stdlib

## Requirements

- Python 3.8+
- [`proton-vpn-cli`](https://protonvpn.com/support/linux-vpn-setup/) installed and signed in

## Install

```bash
curl -o ~/.local/bin/pvpn https://raw.githubusercontent.com/dlocmot/pvpn/main/pvpn
chmod +x ~/.local/bin/pvpn
```

Or clone:

```bash
git clone https://github.com/dlocmot/pvpn.git
install -m755 pvpn/pvpn ~/.local/bin/pvpn
```

## Usage

```bash
pvpn
```

Sign in first if needed:

```bash
protonvpn signin <username>
```

## Keyboard

| Key | Action |
|-----|--------|
| ↑ ↓ | Navigate |
| PgUp PgDn | Scroll fast |
| Enter | Select |
| q / Esc | Back / quit |
| Type | Filter (in search screens) |

## License

MIT
