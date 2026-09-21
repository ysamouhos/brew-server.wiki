# Scope and security

![section](https://img.shields.io/badge/section-security-b8562c)

[← Wiki Home](Home)

---

> ⚠️ This is a lab/experimental core, not a production TETRA SwMI. Digest authentication protects credentials from being sent directly but MD5 Digest is legacy authentication; enable the built-in `[tls]` support (or deploy behind a TLS-terminating proxy) or run on a trusted private network. The server currently has no persistent subscriber database, ACL policy, rate limiting, or HA state replication.

The dashboard is a separate listener with its own auth (`[dashboard.users]`, HTTP Basic) and TLS (`[dashboard.tls]`). Basic auth transmits credentials as reversible base64, so only enable `[dashboard.users]` together with `[dashboard.tls]` (or behind a trusted network) — never run dashboard auth over plain HTTP. With no users configured the dashboard is open to anyone who can reach the port.

> ⚠️ `[dashboard].admins` (see [Dashboard](Dashboard)) only gates `/settings` (viewing/editing server config). It does **not** gate the Control panel — every authenticated dashboard user, admin or not, can still kick subscribers and restart/stop a Basestation BTS from there if `[control]` is enabled. Treat every `[dashboard.users]` credential as privileged for that reason, not just the ones listed in `admins`.
