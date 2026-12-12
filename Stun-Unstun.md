# Stun and unstun

Temporarily disable a radio over the air ("stun") and enable it again
("unstun"), as in ETSI TS 100 392-7 clause 5.4. There is no permanent disable
("kill").

> Added after 2.0.0, on `main`; not in a numbered release yet. Not yet tested
> on air.

## What you need

- brew-server from `main`.
- Stations running a [bost-flowstation](https://github.com/ysamouhos/bost-flowstation)
  build with the `ms-disable` extension (branch `beta` for now).
- Radios programmed to accept enable/disable **without authentication**: the
  command carries no authentication challenge.

## Use it

On the dashboard: **Server settings -> Stunned radios** (admins only). Add an
ISSI to stun it and confirm; remove it to unstun.

| Card shows | Meaning |
|---|---|
| `no answer yet` | The radio has not answered, or is not registered |
| `disabled` / `enabled` | The state the radio reported |
| `failed, code N` | The radio refused, see below |

- A radio that is off gets the command when it next registers.
- An unstun stays listed as `Enable pending` until the radio confirms it.

While a radio is stunned, its station does not serve the radio's call setups,
talk requests, SDS or status. LIP position reports still pass. Calls and SDS
sent *to* the radio are not blocked by the station.

### Failure codes

| Code | Reason given by the radio |
|---|---|
| 1 | Address mismatch |
| 2 | TEI mismatch |
| 3 | TEI and address mismatch |
| 4 | Authentication is required |
| 5 | Encryption is required |
| 6 | Encryption and authentication are required |
| 7 | Authentication not supported |

A radio that does not support enable/disable at all does not answer with a code.

## API

Admin only.

| Request | Effect |
|---|---|
| `GET /api/config/ms-disable` | The list, with the radios' answers |
| `POST /api/config/ms-disable/{issi}` | Stun |
| `DELETE /api/config/ms-disable/{issi}` | Unstun |

## Where the list is kept

```toml
[ms_disable]
path = "ms-disable.json"   # the default
```

The dashboard writes this file; no restart is needed. With
[High availability](High-Availability) the Active node copies the list to the
Standby, which refuses changes of its own. **Upgrade the Standby first.** The
list is not shared with [linked servers](Federation).

## Not the same as the blacklist

The [ISSI blacklist](ISSI-Blacklist) bars a radio inside the server; the radio
itself stays usable. Stun disables the radio itself.

The messages between server and station are in
[Brew extensions](Brew-Extensions), section 13.
