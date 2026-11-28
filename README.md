<h1 align="center">Ivacy VPN Premium - Encrypted Tunneling Client on Windows 10/11</h1>

<p align="center"><i>Ivacy VPN Premium is a Windows desktop client that tunnels traffic through encrypted servers in dozens of countries. This page documents requirements, configuration paths, protocol tradeoffs, shortcuts, CLI flags, and fixes for common Windows 10/11 issues, aimed at admins and power users who need reference material rather than marketing copy.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-44cc11?style=flat&labelColor=1f2328" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-e11d48?style=flat&labelColor=1f2328" alt="Version v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Ivacy VPN Premium on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://rajiv-studio-559.github.io/ivacy-vpn-premium/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## Table of Contents

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#protocol-comparison">Protocol Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Ivacy VPN Premium installs a TAP/TUN adapter and a service that routes traffic through remote gateways. The sections below describe what the client does, who tends to run it, and what the installer places on disk.

### What It Does

The client establishes an encrypted tunnel from the Windows host to an Ivacy gateway and assigns the adapter a private address. Once connected, DNS queries and outbound sockets are redirected through the tunnel, and the tray icon reflects the current protocol and server.

### Who It Is For

Remote workers on untrusted Wi-Fi, users who need region-shifted streaming catalogs, and administrators who want scripted connect and disconnect via the helper binary. Split tunneling and per-app rules make it usable alongside corporate VPN clients on the same machine.

### What Ships in the Build

The installer deploys the GUI client, the `ivacy` helper binary, OpenVPN and WireGuard drivers, the background service, and a default server list. Configuration lives under `%APPDATA%` and `%PROGRAMDATA%`; no separate SDK is required.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 1809 (x64) | Windows 11 23H2 or newer |
| CPU | Dual-core 1.6 GHz | Quad-core 2.4 GHz |
| RAM | 2 GB | 4 GB or more |
| Display | 1024x768 | 1920x1080 |
| Storage | 250 MB free | 500 MB free |
| Network | 1 Mbps down | 25 Mbps down or faster |
| Adapter | Any Ethernet or Wi-Fi | Wi-Fi 5/6 with driver supporting WFP |

## Key Features

* **AES-256 Tunneling** , encrypts traffic on OpenVPN, IKEv2, and WireGuard profiles.
* **Split Tunneling** , routes selected apps or subnets outside the tunnel by process or CIDR.
* **Kill Switch** , blocks all egress when the tunnel drops, configurable per profile.
* **Server Catalog** , exposes gateways in 60+ countries with per-server load metrics.
* **Dedicated IP** , binds a static address to your account for inbound services.
* **Streaming Mode** , selects optimized gateways for Netflix, BBC iPlayer, and Prime Video catalogs.
* **10-Device Concurrent Sessions** , allows simultaneous logins on ten devices per account.
* **CLI Control** , connects, disconnects, and switches servers from scripts via `ivacy.exe`.

## Configuration

| Path | Purpose |
|---|---|
| `%APPDATA%\Ivacy\config.json` | Primary user settings: protocol, last server, split-tunnel rules |
| `%LOCALAPPDATA%\Ivacy\logs\` | Rolling client and service logs (`client.log`, `service.log`) |
| `%PROGRAMDATA%\Ivacy\servers.json` | Cached server catalog refreshed on launch |
| `%PROGRAMDATA%\Ivacy\certs\` | CA bundle and per-gateway certificates |
| `%APPDATA%\Ivacy\profiles\` | Exported connection profiles (`.ovpn`, `.conf`) |
| `%LOCALAPPDATA%\Ivacy\cache\` | Tray icon state, autoupdate staging, telemetry spool |

| Setting | Default | Notes |
|---|---|---|
| Protocol | OpenVPN (UDP) | Switch to WireGuard for throughput, IKEv2 for mobile handoff |
| Auto-connect on launch | Off | Toggle in Settings > General > Startup |
| Kill switch | Off | Recommend enabling for public Wi-Fi; applies per profile |
| Split tunneling | Disabled | Scope to apps (process name) or subnets (CIDR) |
| Update channel | Stable | `Beta` exposes early builds with new gateways |
| Log level | Info | `Debug` writes verbose packet traces, increases disk use |
| Telemetry | On | Disable in Settings > Privacy; no effect on subscription |

## Protocol Comparison

| Protocol | Typical Throughput | Handshake Latency | CPU Overhead | Best For |
|---|---|---|---|---|
| OpenVPN (UDP) | 150-300 Mbps | 400-800 ms | Moderate (single-threaded) | Default balance of speed and firewall traversal |
| OpenVPN (TCP) | 80-150 Mbps | 500-1000 ms | Moderate | Restrictive networks that block UDP |
| WireGuard | 400-900 Mbps | 80-200 ms | Low | Streaming, large downloads, gaming |
| IKEv2/IPsec | 200-500 Mbps | 100-300 ms | Low | Laptops switching between Wi-Fi and Ethernet |
| PPTP | 50-100 Mbps | 100-200 ms | Very low | Legacy interop only, not recommended |

## Keyboard Shortcuts

| Action | Shortcut |
|---|---|
| Show or hide main window | `Ctrl+Shift+I` |
| Connect to last server | `Ctrl+Shift+C` |
| Disconnect current tunnel | `Ctrl+Shift+D` |
| Open server picker | `Ctrl+Shift+S` |
| Copy current public IP to clipboard | `Ctrl+Shift+P` |
| Refresh server catalog | `F5` |
| Cycle protocol (OpenVPN > WireGuard > IKEv2) | `Ctrl+Tab` |
| Open Settings | `Ctrl+,` |
| Tray: connect | Right-click tray icon > Connect |
| Tray: quit client | Right-click tray icon > Exit |

## Command-Line Options

| Flag | Argument | Purpose |
|---|---|---|
| `--connect` | `<server-id>` | Connect to a specific gateway by ID or name |
| `--disconnect` | none | Tear down the active tunnel |
| `--protocol` | `ovpn\|wg\|ikev2` | Override protocol for the session |
| `--split` | `<process\|cidr>` | Apply a split-tunnel rule for this session |
| `--killswitch` | `on\|off` | Enable or disable the kill switch |
| `--status` | none | Print connection state as JSON and exit |
| `--log-level` | `debug\|info\|warn\|error` | Set verbosity for the current process |
| `--headless` | none | Run without tray icon, suitable for services |

```bash
ivacy.exe --connect "us-east-1" --protocol wg --killswitch on --log-level info
```

| Exit Code | Meaning |
|---|---|
| 0 | Success |
| 1 | Authentication failed |
| 2 | Server unreachable |
| 3 | Tunnel established but no route assigned |
| 4 | Kill switch blocked egress after failure |

## Troubleshooting

### Tunnel connects but no traffic flows

The tray icon shows Connected, yet browsers time out and DNS lookups fail.

1. Run `ipconfig /all` and confirm the Ivacy adapter has a 10.x address and gateway.
2. Switch protocol to OpenVPN (TCP) to bypass UDP filtering on the local network.
3. Flush DNS with `ipconfig /flushdns` and `netsh winsock reset`, then reboot.
4. Check `%LOCALAPPDATA%\Ivacy\logs\client.log` for route injection errors.
5. Disable third-party firewall or endpoint protection temporarily to isolate interference.

### Kill switch blocks all traffic after crash

After a forced close or power event, the kill switch leaves WFP filters active and nothing egresses.

1. Reopen the client and let the service reconcile state.
2. If the client will not start, run `ivacy.exe --killswitch off` from an elevated prompt.
3. Verify WFP rules with `netsh wfp show state`, then remove Ivacy filters.
4. Restart the `IvacyService` Windows service via `services.msc`.
5. Reconnect and confirm the kill switch toggles as expected in Settings.

### Split tunneling ignores selected apps

Apps marked for bypass still appear to route through the tunnel.

1. Confirm the app launched after the tunnel was established, not before.
2. Switch split-tunnel scope from process name to CIDR subnet.
3. Check whether the target app uses DNS-over-HTTPS, which may resolve through the tunnel.
4. Verify the rule is persisted in `%APPDATA%\Ivacy\config.json` under `split_tunnel.rules`.
5. Restart the client so the service reloads rule state.

### Streaming gateway returns proxy error

Netflix or BBC iPlayer shows a proxy-detection page despite a US or UK gateway.

1. Pick the "Streaming" tag in the server picker rather than a generic gateway.
2. Clear browser cache and cookies for the streaming domain.
3. Switch from OpenVPN to WireGuard; some catalogs score protocols differently.
4. Try two or three alternate gateways within the same country.
5. If the block persists, open a ticket with the gateway ID from `--status` output.

## FAQ

### Can I run Ivacy VPN Premium alongside a corporate VPN client?

Yes, but the corporate client and Ivacy both install TAP/WFP filters, so routes must be split explicitly. Use split tunneling to exclude the corporate subnets, or run Ivacy in a Hyper-V container.

### Does the CLI require administrator rights?

Connecting, disconnecting, and status queries run as a standard user. Changing kill switch state, split-tunnel rules, or the adapter driver requires elevation because those operations write to WFP and the service configuration.

### Which gateways support dedicated IP?

Dedicated IP is sold as an add-on and is available only on a subset of gateways, currently US, UK, Canada, Germany, Netherlands, and Singapore. The server picker labels eligible gateways with a "Dedicated" badge.

## Notes

Ivacy and Ivacy VPN are trademarks of their respective owner. Windows is a trademark of Microsoft Corporation. Configuration paths, protocol names, and CLI flags reflect the current Windows 10/11 build and may change in future releases; verify against your installed version.