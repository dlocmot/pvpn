# pvpn

A terminal UI for [ProtonVPN](https://protonvpn.com) on Linux, built with Python and curses. No external dependencies beyond the ProtonVPN CLI itself.

```
  PROTON VPN                          ●  PE#52  WIREGUARD  17% load
╭─────────────────── Main menu ─────────────────────╮
│                                                   │
│  ▸  Disconnect                                    │
│     Reconnect                                     │
│     Settings                                      │
│     Account                                       │
│     Quit                                          │
│                                                   │
╰───────────────────────────────────────────────────╯
  ↑↓  Enter=select  q=quit
```

## Features

- Connect to fastest, by country, by city, by server ID, P2P, Secure Core, Tor, or random
- Searchable country and city pickers with live filtering
- Full settings panel: NetShield, Kill Switch, Port Forwarding, VPN Accelerator, Moderate NAT, IPv6
- Animated spinner while connecting / disconnecting
- Live status bar: server, protocol and load — refreshes every 8 seconds
- Scroll indicator on long lists
- Zero external dependencies — pure Python stdlib + curses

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

## Keyboard shortcuts

| Key | Action |
|-----|--------|
| `↑` `↓` | Navigate |
| `PgUp` `PgDn` | Scroll fast |
| `Enter` | Select |
| `q` / `Esc` | Back / quit |
| Type letters | Filter (search screens) |
| `Backspace` | Clear filter |

## License

[MIT](LICENSE)
