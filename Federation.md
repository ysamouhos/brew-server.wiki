# Federation (server-to-server)

![section](https://img.shields.io/badge/section-subsystem-2f9e44)

[← Wiki Home](Home)

---

Multiple brew-server instances can be linked together so calls, SDS and
subscriber/group registrations reach a remote site's Basestations and mobile
stations -- e.g. a chain (A-B-C) or a star (a hub with several spokes). A peer
link connects and authenticates exactly like a Basestation does, over the same
Brew WebSocket protocol, just tagged `X-Brew-Mode: Peer`. Enable it in
`[federation]`:

```toml
[federation]
enabled = true
loop_safe = false                # true on every server: rings/full mesh allowed (1.13.0+)
keepalive_interval_seconds = 15  # WebSocket ping interval on every peer link; 0 = off
keepalive_timeout_seconds = 45   # close a link silent this long (min 2x interval)

[[federation.peers]]
name = "site-b"
remote_host = "10.0.0.20:9000"   # the peer's Brew listener, same port a Basestation uses
path = "/brew"
username = "9000001"             # only needed if the peer has [auth] enabled
password = "change-me-federation"
reconnect_interval_seconds = 15
tls = false                      # true if the peer has [tls] enabled: https:// + wss://
tls_ca_path = "/etc/ssl/certs/ca-certificates.crt"
tls_server_name = ""             # empty = host part of remote_host
tls_pinned_cert_path = ""        # self-signed peer: copy of its certificate PEM
enabled = true
```

Each `[[federation.peers]]` entry is one **outbound** link this server dials
(with reconnect on failure/drop). The far end needs no matching peer entry to
*accept* a connection -- an inbound link just authenticates like a Basestation
would (HTTP Digest if `[auth]` is enabled there) and is recognized as a peer
from the `X-Brew-Mode: Peer` header, same as any other Brew connection.

**How routing works.** There is no separate federation routing table to
configure (which ISSI/GSSI lives behind which peer): registrations propagate
peer to peer automatically. When a subscriber registers or affiliates to a
group anywhere in the topology, every server relays what it learns to its
*other* peers (never back out the link it arrived on), so the whole tree
converges on a shared picture of who is reachable where -- similar in spirit
to distance-vector routing. A private/group call or SDS to a destination not
registered locally then routes to whichever peer link that destination was
learned through, the same way it already routes to any other connected
client; there is no federation-specific call/SDS handling at all, hop to hop
it just resolves the destination and forwards. A newly (re)connected peer is
sent a full snapshot of everything this server currently knows so it isn't
blind to registrations that predate the link.

**Topology.** With the default `loop_safe = false` the split-horizon
relaying is only correct for a loop-free topology -- a chain or a star, i.e.
any tree of peer links. A topology with a cycle (e.g. a full mesh, or two
independent paths between the same two servers) can loop indefinitely.

**Loop-safe federation (`loop_safe`, 1.13.0+).** With `loop_safe = true` on
every server, any topology is safe -- rings, full meshes and redundant links.
It is negotiated per link with the `X-Brew-Federation` header (on links we
dial and links we accept, even with `enabled = false`). Registrations then
travel as path-vector route adverts (origin server, registration clock,
servers crossed) instead of relayed SUB messages: the newest registration of
an ISSI wins network-wide, it is reached by the shortest loop-free path, and
routing fails over when a link drops. Links to a peer without it (older
version or `loop_safe = false`) keep the split-horizon relay, so such a peer
must hang off the mesh by a single link. Enable it on all servers first, then
add the redundant links, and keep the servers' clocks on NTP.

**Keepalive.** Every federation link -- outbound peers and any peer that dials
in, even with `enabled = false` -- is pinged every
`keepalive_interval_seconds` (default 15). A link that has received nothing,
not even a pong, for `keepalive_timeout_seconds` (default 45, raised to at
least twice the interval) is closed: its registrations are withdrawn and an
outbound link is redialled, instead of a half-open link silently swallowing
calls. Any WebSocket peer answers pings, older brew-server versions included.
`keepalive_interval_seconds = 0` turns both off.

From 1.17.0 the same keepalive also covers Basestation and Terminal
connections (see [Dashboard](Dashboard)), so the setting is shared by all links.

**TLS links.** Set `tls = true` on a peer whose `[tls]` is enabled: discovery
then goes over `https://` and the link over `wss://`. The peer's certificate
must chain to a CA in `tls_ca_path` (default: the Debian/Ubuntu/Alpine system
bundle; RHEL: `/etc/pki/tls/certs/ca-bundle.crt`) and be valid for
`tls_server_name` (also sent as SNI; empty = the host part of `remote_host`).
For a self-signed peer, point `tls_pinned_cert_path` at a copy of its
certificate (the PEM in the peer's `[tls] cert_path`): exactly that
certificate is then trusted, whatever its issuer, name or expiry, and
`tls_ca_path`/`tls_server_name` are ignored. See [TLS](TLS).

**Authentication.** If the peer has `[auth]` enabled, our `username`/`password`
must be in its `[auth.users]`. Since 1.13.0 the discovery request carries
`User-Agent: brew-server/<version>`, `X-Brew-Mode: Peer` and `X-Brew-Version`,
so the far end registers the link as a peer (not a Basestation) in both
directions.

**Scope.** This covers private/group call routing and SDS forwarding across
peers. Basestation telemetry (RF/DSP health, per-station registration lists)
is not relayed across federation links in this version -- each server's
dashboard only shows telemetry for Basestations connected directly to it.
