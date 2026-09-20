# TLS

![section](https://img.shields.io/badge/section-security-b8562c)

[← Wiki Home](Home)

---

Brew can terminate TLS natively so Basestations connect over `wss://` / `https://` without a reverse proxy. Enable it in `[tls]`:

```toml
[tls]
enabled = true
cert_path = "/etc/brew-server/tls/cert.pem"
key_path = "/etc/brew-server/tls/key.pem"
```

`cert_path` is a PEM certificate chain (leaf first, then any intermediates) and `key_path` is the matching PEM private key (PKCS#8 or RSA). When `enabled = true` the listener serves HTTPS on the same `listen` address, so clients, the discovery GET, session WebSockets, and the dashboard all move to `https://`/`wss://`. The same `cert_path`/`key_path` shape is used by `[telemetry.tls]` and `[control.tls]` too, so one cert (issued the way this page describes) can cover all three listeners.

## Generate a CA-signed certificate (recommended)

A bare self-signed leaf certificate works for the server, but gives Basestations nothing to verify it against except "trust on first use" — there's no chain to check. Standing up a small local CA instead lets a Basestation (FlowStation) actually **verify** the server's certificate, and it costs one extra `openssl` step.

> ℹ️ FlowStation's own `[telemetry]`/`[command]` config sections have a `ca_cert` field for exactly this: "Optional path to a DER-encoded CA certificate for self-signed TLS" (see `sec_telemetry.rs`/`sec_control.rs`). Point it at the `ca.der` this section produces and FlowStation will verify brew-server's certificate against that CA, instead of either trusting a bare self-signed cert with no chain or needing a publicly-trusted CA.

**1. Create the CA** (one key/cert pair, kept private — this signs every server cert you issue):

```bash
mkdir -p ca tls
openssl genrsa -out ca/ca-key.pem 4096
openssl req -x509 -new -nodes -key ca/ca-key.pem -sha256 -days 3650 \
  -subj "/CN=brew-server-ca" -out ca/ca-cert.pem
```

**2. Issue a server certificate signed by that CA** (repeat this step per server/hostname; the CA from step 1 is reused):

```bash
openssl genrsa -out tls/key.pem 2048
openssl req -new -key tls/key.pem -subj "/CN=brew-server" -out tls/server.csr
openssl x509 -req -in tls/server.csr -CA ca/ca-cert.pem -CAkey ca/ca-key.pem \
  -CAcreateserial -days 825 -sha256 \
  -extfile <(printf "subjectAltName=DNS:brew-server,DNS:localhost,IP:127.0.0.1") \
  -out tls/cert.pem
rm tls/server.csr
```

Adjust the `subjectAltName` list to match every hostname/IP Basestations and browsers will actually use to reach this server — TLS clients verify the cert against the address they connected to, not the `CN`.

**3. Export the CA certificate as DER** for FlowStation's `ca_cert` setting (PEM is text/base64; FlowStation's field wants the binary DER form):

```bash
openssl x509 -in ca/ca-cert.pem -outform der -out ca/ca.der
```

**4. Distribute `ca/ca.der`** to each FlowStation deployment and point its Telemetry/Control config at it:

```toml
[telemetry]
host = "brew-server.example.com"
port = 9001
use_tls = true
ca_cert = "/etc/flowstation/ca.der"
username = "bts"
password = "x"

[command]
host = "brew-server.example.com"
port = 9002
use_tls = true
ca_cert = "/etc/flowstation/ca.der"
username = "station"
password = "x"
```

(`[command]` is FlowStation's name for what this server's config calls `[control]` — same TLS listener, see [Basestation Control](Basestation-Control).)

Keep `ca/ca-key.pem` private and offline once you're done issuing certs — it's the only file that can mint a certificate FlowStation will trust. `ca/ca-cert.pem` (PEM) and `ca/ca.der` (DER) are both just the public CA certificate in two encodings; only `ca.der` is distributed to Basestations, since that's the format FlowStation's `ca_cert` field expects.

## Self-signed (quick lab use only)

Without a CA, a bare self-signed cert still works for testing — browsers/clients that don't verify (or that you configure to skip verification) will connect fine, but there's no chain for FlowStation's `ca_cert` to check against.

```bash
mkdir -p tls
openssl req -x509 -newkey rsa:2048 -nodes -days 365 \
  -keyout tls/key.pem -out tls/cert.pem -subj "/CN=brew-server"
```

## Docker

Mount the certs (the provided `docker-compose.yml` mounts `./tls` to `/etc/brew-server/tls`) and set the paths accordingly.
