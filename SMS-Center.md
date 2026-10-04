# SMS Center

![section](https://img.shields.io/badge/section-subsystem-2f9e44) ![since](https://img.shields.io/badge/since-1.10.0-2c7fb8)

[← Wiki Home](Home)

---

Store-and-forward for **individual SDS**. Without it, an SDS addressed to an
ISSI that is offline everywhere on the Brew network is dropped ("SDS has no
registered destination"). With the SMS Center enabled the message is saved to
a JSON file and delivered as soon as that ISSI registers again, on **any**
Basestation or federation peer.

```toml
[sms_center]
enabled = true
path = "sms-center.json"
message_ttl_seconds = 604800          # keep undelivered messages 7 days
only_known_destinations = true        # only ISSIs that have registered here before
exclude_protocol_ids = [10]           # never store LIP (0x0A) position reports
max_messages_per_destination = 50
max_messages_total = 5000
send_status_reports = true            # SDS-TL "stored" / "expired" reports to the sender
delivery_delay_ms = 2000              # wait after registration before delivering
delivery_spacing_ms = 1500            # gap between queued messages to one ISSI
ack_timeout_seconds = 30              # no SDS_REPORT from the BS within this -> retry
retry_interval_seconds = 60
max_attempts = 10                     # 0 = retry until TTL
```

## Settings

| Key | Default | Meaning |
|---|---|---|
| `enabled` | `true` | Turn store-and-forward on/off. |
| `path` | `sms-center.json` | JSON file holding the queue and the set of known ISSIs. Rewritten atomically (`<path>.tmp` + rename) on every change. |
| `message_ttl_seconds` | `604800` (7 days) | How long an undelivered message is kept before it is discarded. |
| `only_known_destinations` | `true` | Only queue for ISSIs that have registered on this server at least once (avoids queuing for gateway/app ISSIs or GSSIs). |
| `exclude_protocol_ids` | `[10]` | SDS protocol identifiers (first payload byte) never stored. Default excludes LIP positions (0x0A) — stale positions are useless. |
| `max_messages_per_destination` | `50` | Per-ISSI queue limit. |
| `max_messages_total` | `5000` | Global queue limit. |
| `send_status_reports` | `true` | Send the originator SDS-TL reports: 0x22 "destination not reachable, message stored" on queueing; 0x48 "validity period expired" / 0x4A "delivery failed" if later discarded. Only when the sender requested a delivery report. |
| `delivery_delay_ms` | `2000` | Wait after the ISSI registers before delivering, so the Basestation finishes registration signalling. |
| `delivery_spacing_ms` | `1500` | Gap between consecutive queued messages to the same ISSI. |
| `ack_timeout_seconds` | `30` | No `SDS_REPORT` from the destination Basestation within this → attempt counted as failed. |
| `retry_interval_seconds` | `60` | Minimum time between retries while the destination stays registered. |
| `max_attempts` | `10` | Delivery attempts before a message is dropped (`0` = retry until TTL). |

## How it works

1. `SHORT_TRANSFER` arrives with no route → the SDS route is flagged for offline storage.
2. The following `SDS_TRANSFER` payload is stored. If the sender asked for an
   SDS-TL delivery report it receives 0x22 (stored).
3. The destination registers (`SUB_REGISTER`/`SUB_REREGISTER`) → the server
   originates the stored SDS towards that Basestation as a normal
   `SHORT_TRANSFER` + `SDS_TRANSFER` **from the original sender**, so the radio
   sees the real source and its own SDS-TL report goes back end-to-end.
4. The destination Basestation answers `SDS_REPORT` → the message is removed.
   No report within `ack_timeout_seconds` → retried by the periodic sweep.

With [high availability](High-Availability.md) the Standby keeps a live copy
of the Active node's queue, so queued messages survive a failover.

## Dashboard / API

- Page: `/sms-center` — the current queue.
- `GET /api/sms-center` — queue as JSON.
- `DELETE /api/sms-center/{id}` — delete a queued message (dashboard admins only, see [Web monitoring dashboard](Dashboard)).

See also [SDS routing](SDS-Routing).
