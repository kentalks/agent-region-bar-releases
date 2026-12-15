# Agent Network Helper (AgentRegionBar)

English | [简体中文](README.zh-CN.md)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A macOS menu bar / Windows system tray utility that periodically checks the country/region of your current egress IP, the network path, and whether the target services are reachable, and shows the status in the menu bar or system tray — so you do not have to open a checking web page every time.

## Features

- The status item shows a colored dot plus the country code: green (normal), red (egress country hits the restricted list), gray (unreachable), orange (rejected or rate-limited), yellow (no country code returned)
- The menu shows:
  - Active probe target (defaults to generic Cloudflare endpoints; switchable in the menu across common AI Agent services)
  - Egress IP, Cloudflare colo, WARP status
  - Response latency of primary and secondary probe endpoints
  - Network path: the actual egress interface toward the target (TUN proxy / system proxy / direct)
  - Whether the UDP egress matches the TCP egress (requires "UDP egress probe", off by default)
  - A notice when the egress is IPv6
  - Failure classification: network unreachable, rejected (HTTP status code), malformed response
- Egress IP change history (stored locally only)
- Start at login (toggleable)
- A system notification when the status changes
- Optional: third-party IP risk score (off by default; when enabled, your egress IP is sent to that third-party service)
- Optional: UDP egress probe (off by default; when enabled the app binds a UDP socket, and the macOS firewall may ask whether to allow incoming connections. The app never listens on any port, so allowing is fine)

## What it does not do

- It does not provide a proxy, switch nodes, or change any network configuration
- It does not bypass, circumvent, or modify any service's access restrictions
- It only reads and displays your machine's current network status

## Compliance and disclaimer

- This project is an independent open-source utility and is not affiliated with, endorsed, authorized, or sponsored by any AI / Agent service provider.
- Users are responsible for making sure their use complies with the terms of service of the services they access and with the laws and regulations of their region.
- The "restricted list" inside the tool is a heuristic list compiled by a third party; it is not the official policy of any Agent service provider. Please refer to each provider's official documentation for supported regions.
- By default, the tool requests the following public endpoints; their availability and terms are determined by their respective providers:
  - `https://www.cloudflare.com/cdn-cgi/trace` and `https://1.1.1.1/cdn-cgi/trace`: anonymous diagnostic endpoints on Cloudflare's edge; requests carry no login credentials (when you switch to another Agent target in the menu, the corresponding public endpoints are probed instead)
  - `https://ip.net.coffee/api/iprisk/{ip}`: requested only when you manually enable "third-party IP risk score"

## Requirements

macOS version:

- macOS 13 or later
- Xcode or Xcode Command Line Tools (provides Swift 5.9 or later)

Windows version:

- Windows 10 or later
- .NET 8 SDK

## Build

```bash
./build.sh
```

The output is `build/mac/<arch>/AgentRegionBar.app` (for example `build/mac/arm64/`). The app icon is drawn by `tools/make-icon.swift` and compiled into an `.icns`.

It builds for the host architecture by default; to cross-compile: `./build.sh x86_64` (Intel) or `./build.sh arm64`.

## Usage

```bash
open build/AgentRegionBar.app   # menu bar resident, not shown in the Dock
```

Command-line modes:

| Command | Purpose |
| --- | --- |
| `--once` | Run one check and print JSON |
| `--once --target <target>` | Specify the probe target (defaults to `general`) |
| `--once --risk` | Same, plus the third-party IP risk score |
| `--once --udp` | Same, forcing the UDP egress probe on |
| `--notify-status` | Show the system notification authorization status (must be run from inside the .app bundle) |
| `--selftest` | Print the menu text for each verdict branch using constructed snapshots |
| `--preview <path>` | Run one check, print the menu text, and render the status item appearance to a PNG |
| `--autostart on/off/status` | Enable, disable, or check start at login |

Start at login uses macOS 13+'s native `SMAppService.mainApp` (managed under System Settings → General → Login Items & Extensions) and automatically cleans up any legacy `~/Library/LaunchAgents/local.agentregionbar.plist`.

## Windows version

The source lives in `windows/AgentRegionBar/` (C# / .NET 8 / WinForms). It shares the same verdict logic as the macOS version, but the UI is implemented separately.

Build a single-file exe (self-contained, so the target machine does not need .NET):

```bash
dotnet publish windows/AgentRegionBar/AgentRegionBar.csproj \
  -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -o out
```

The output is `out/AgentRegionBar.exe`; unzip and run, no installer needed. The workflow in `.github/workflows/windows.yml` builds on windows-latest and runs smoke tests (`--once`, `--selftest`, `--render-icon`). Downloaded artifacts can be placed in `build/windows/x64/`, mirroring `build/mac/<arch>/` on macOS.

Differences from the macOS version:

- The status is shown in the system tray: the tray icon is a colored dot, with the country code overlaid when the size allows; the country code and egress IP also appear in the hover tooltip.
- Notifications use tray balloons (`ShowBalloonTip`), so no separate system authorization is needed.
- Start at login is written to `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`; disabling it deletes that value.
- Settings and egress IP history are stored in `%LOCALAPPDATA%\AgentRegionBar`.
- Command-line modes match the macOS version (including `--udp`), plus `--render-icon <path>` to render the tray icons offline.

## Directory layout

```
Package.swift                 Swift package definition
build.sh                      Build: compile -> draw icon -> compile .icns -> assemble .app
Resources/Info.plist          App configuration
tools/make-icon.swift         App icon drawing
Sources/AgentRegionBar/
  main.swift                  Entry point: CLI modes and menu bar startup
  AppDelegate.swift           Status item, menu, timer, notifications, settings
  Checker.swift               Network probing and failure classification
  NetworkProbe.swift          Actual egress interface, system proxy, UDP (STUN) probe
  MenuModel.swift             Menu content (pure data, can be self-tested offline)
  Model.swift                 Data models, verdict levels, restricted list
  AutoStart.swift             Start at login
  IPHistory.swift             Egress IP change history
  StatusAppearance.swift      Status item dot and short text
  Preview.swift               Offline rendering of the status item appearance
windows/AgentRegionBar/       Windows version (C# / .NET 8 / WinForms)
  Program.cs                  Entry point: CLI modes and tray startup
  TrayApp.cs                  Tray icon, context menu, timer, balloon notifications
  Checker.cs                  Network probing and failure classification
  NetworkProbe.cs             Actual egress interface, system proxy, UDP (STUN) probe
  MenuModel.cs                Menu content (pure data, can be self-tested offline)
  Models.cs                   Data models, verdict levels, restricted list
  AutoStart.cs                Start at login (registry Run key)
  IPHistory.cs                Egress IP change history
  StatusIcon.cs               Tray icon drawing
  Settings.cs                 Local settings
  SelfTest.cs / Cli.cs        Self-test and CLI modes
.github/workflows/windows.yml  Windows build and smoke tests
.github/workflows/release.yml  Cross-platform build and public Release publishing
```

## Known limitations

- The verdict list is heuristic and may not match a service's actual policy
- No DNS leak detection: a native app cannot observe the system's DNS resolution path from inside the process
