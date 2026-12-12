# brew-server wiki

![build](https://img.shields.io/badge/docs-wiki-2c7fb8) ![status](https://img.shields.io/badge/project-experimental-e8a33d)

Configuration and feature documentation, one page per section/function.

🏷️ **Current release: 2.0.0**
📋 **What's new in each release:** [CHANGELOG.md](https://github.com/ysamouhos/brew-server/blob/main/CHANGELOG.md)
🚀 **How to build/run the server:** [README.md](https://github.com/ysamouhos/brew-server/blob/main/README.md)

---

## Getting started

| Page | What's in it |
|---|---|
| [Compatibility note](Compatibility-Note) | Current limitations vs. the Brew spec |
| [Configuration](Configuration) | Core `brew-server.toml` settings |
| [TLS](TLS) | Native HTTPS/WSS termination |
| [Basestation side](Basestation-Setup) | Pointing a Basestation at this server |
| [Protocol version negotiation](Protocol-Version-Negotiation) | Brew v0/v1 |

## Call and message routing

| Page | What's in it |
|---|---|
| [SDS routing](SDS-Routing) | `SHORT_TRANSFER`/`SDS_TRANSFER`/`SDS_REPORT` flow |
| [Group priority / pre-emption](Group-Priority) | Floor pre-emption rules |
| [Private/simplex routing](Private-Simplex-Routing) ⚠️ *experimental* | Private-call state machine, Brew↔SIP handoff |
| [Routing](Routing) | DGNA to several radios, talkgroup pools |
| [Handover](Handover) | Radios keep group and individual calls when moving between Basestations |
| [Late entry](Late-Entry) | Join running group calls mid-over |
| [Roaming](Roaming) | Kick stale registrations on old Basestations |
| [ISSI blacklist](ISSI-Blacklist) | Bar individual radios |
| [Stun and unstun](Stun-Unstun) | Temporarily disable a radio over the air (`[ms_disable]`) |
| [ISSI allowlist](ISSI-Allowlist) | Closed network: only listed ISSIs may communicate |
| [Troubleshooting](Troubleshooting) | Registered but no inter-BS calls |

## Optional subsystems

| Page | What's in it |
|---|---|
| [Basestation Telemetry](Basestation-Telemetry) ⚠️ *experimental* | RF/DSP health, SDS log, emergency alarms |
| [Basestation Control](Basestation-Control) ⚠️ *experimental* | Kick MS, DGNA, live SDS, restart/stop |
| [SIP / VoIP](SIP-VoIP) | Extensions, trunks, voice routes, ACELP↔G.711 |
| [Federation](Federation) | Server-to-server linking |
| [Multi Network](Multi-Network) | Bridge talkgroups, calls and SDS to other Brew networks (`[multi_network]`) |
| [Brew extensions](Brew-Extensions) | The protocol behind roaming and Multi Network, for other implementers |
| [Basestation locations](Basestation-Locations) | Fixed map markers |
| [SMS Center](SMS-Center) | Store-and-forward SDS for offline ISSIs (`[sms_center]`) |
| [APRS](APRS) | Forward MS positions to APRS-IS |
| [Persistent history](Persistent-History) | The `[storage]` log and `brew-history` tool |
| [High availability](High-Availability) | Active/standby pair sharing a virtual IP, with replication (`[ha]`) |

## Operations

| Page | What's in it |
|---|---|
| [Web monitoring dashboard](Dashboard) | Live pages, position mapping, auth/HTTPS |
| [Dashboard users](Dashboard-Users) | Logins and roles for the dashboard |
| [Fleet Control](Fleet-Control) | Managing and updating Basestations |
| [Parrot](Parrot) | Echo test talkgroup |
| [Security](Security) | Scope, auth, what this server is not |
