# Persistent history

![section](https://img.shields.io/badge/section-storage-8a8a8a)

[← Wiki Home](Home)

---

Completed calls and SDS are written to an append-only binary log (`bincode`-framed,
crash-safe on read) and replayed on startup, so call/SDS history and counters
survive restarts. Configured under `[storage]`:

```toml
[storage]
enabled = true
path = "brew-history.bin"
```

It keeps everything with no rotation. A torn trailing record from a hard crash
is detected and skipped.

SDS entries observed on a Basestation [Telemetry](Basestation-Telemetry.md)
channel (`SdsLog`) are also appended to the same log, tagged with the
reporting station, so the Telemetry SDS Log survives a server restart instead
of resetting with the BTS's live in-memory state.

With [high availability](High-Availability.md) the Standby keeps a copy of the
Active node's log (records already present are not added twice), so history
survives a failover.

Read the log with the bundled `brew-history` tool:

```bash
brew-history brew-history.bin            # readable text
brew-history brew-history.bin --json     # pipe into jq
```

## Retention (1.21.0)

The history log is kept small with three `[storage]` settings (0 = no limit):

```toml
[storage]
keep_days = 7
max_calls = 2000
max_sds   = 2000
```

- Older entries and those over the limit are dropped at start and once an hour.
  The log is rewritten; its format is unchanged.
- The call / SDS totals keep counting dropped entries (`<path>.totals`).
- Admins can clear all calls or all SDS on the dashboard's Calls / SDS pages;
  the totals stay.
- With [high availability](High-Availability.md), a Standby whose copy position
  no longer fits the rewritten log starts over and skips what it has.
