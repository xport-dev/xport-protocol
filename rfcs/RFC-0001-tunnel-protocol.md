```
RFC:           0001
Title:         xPort Tunnel Protocol
Author:        Sascha Klein <akyroslabs@gmail.com>
Status:        Stable
Supersedes:    none
Superseded-by: none
```

# RFC-0001 — xPort Tunnel Protocol

## 1. Introduction

This document specifies the xPort tunnel protocol between the CLI client
(`xport-dev/xport-cli`) and the relay (`xport-dev/xport-relay`): how a
local service gets a public URL. The text is normative for the shipped
implementation; where it is intentionally looser, an *Implementation
note* says so. The key words `MUST`, `MUST NOT`, `SHOULD`, `SHOULD NOT`,
and `MAY` are to be interpreted as described in RFC 2119.

### 1.1 Terminology

| Term | Meaning |
| ---- | ------- |
| relay | Public server accepting client connections, resolving host labels to sessions, bridging tunneled traffic. |
| client / gateway | The CLI on the developer's machine / the optional TLS-terminating edge routing by host name in front of the relay. |
| session / host label | One registered tunnel: a public name (the first DNS label, `demo.xport.sh` → `demo`) bound to a local target for a bounded lifetime. |
| visitor | Public HTTP client (browser, API consumer) hitting the session's URL. |
| traffic policy | Optional per-session CEL rule set enforced by the relay on public traffic (Section 4.5). |
| TCP session | A session registered with `mode: "tcp"`: the relay listens on a dedicated TCP port and relays raw byte streams instead of HTTP (Section 5.4). |

## 2. Architecture

All connections are client-initiated (the client is typically behind NAT);
the relay never dials out. Three planes exist: **control** (`/v1/control`:
registration, heartbeats, teardown), **data** (`/v1/data`: standing
connections the relay consumes one request each), and **public** (`/`:
visitor HTTP traffic routed by host label).

```text
visitor ──HTTPS──> gateway? ──> relay ──WS(data)──> client ──HTTP──> target
                        ▲              ▲──WS(control)──┘
```

## 3. Transport

Both planes use WebSocket (RFC 6455) over TLS (`wss`); client-facing
endpoints additionally authenticate with a bearer token (Section 7.3).
Control messages are JSON documents, one per **text** frame. Data
connections carry a raw byte stream over **binary** frames (one binary
message per write; reads concatenate payloads; text frames ignored). No
message-level framing exists beyond this — HTTP semantics (Section 5)
delimit the stream.

The relay MAY accept `ws://` (unencrypted) for development; production
relays MUST terminate TLS at the gateway or at the relay itself.

## 4. Control plane

Endpoint: `wss://<relay>/v1/control`. The first message on a new control
connection MUST be `register`, within **30 s** (register timeout), else the
relay rejects the connection. Each message is one JSON text frame with a
`type` discriminator; unknown types are ignored.

### 4.1 Messages

| Type | Direction | Meaning |
| ---- | --------- | ------- |
| `register` | client → relay | Request a session (Section 4.2) |
| `registered` | relay → client | Session granted (Section 4.3) |
| `error` | relay → client | Registration rejected; carries `error` (human-readable) and optional `code` (machine-readable, Section 8.2) |
| `ping` | client → relay | Heartbeat |
| `pong` | relay → client | Heartbeat reply |
| `close` | client → relay | Graceful teardown of this session |

### 4.2 `register`

```json
{"type":"register","name":"demo","target":"http://localhost:3000","expires":"30m","password":"optional-shared-secret"}
```

| Field | Type | Required | Meaning |
| ----- | ---- | -------- | ------- |
| `type` | string | yes | Constant `register`. |
| `mode` | string | no | Session mode: absent/`"http"` (default) or `"tcp"`. TCP sessions relay raw byte streams over a dedicated relay TCP port (Section 5.4). With `mode: "tcp"` the fields `domain`, `password`, and `policy` MUST be absent — they are HTTP concepts and a server rejects their combination with a TCP session. Servers without TCP support reject the mode (`tcp_unavailable`). |
| `name` | string | no | Requested host label. Absent → server assigns a random 5-char Crockford base32 ID (`0-9 a-v` minus `i`,`l`,`u`; 32 symbols). |
| `target` | string | no | Local service URL the client replays to, e.g. `http://localhost:3000`. |
| `expires` | string | no | Requested lifetime as a duration string (`30m`, `2h`). Absent → default **24 h**; above the maximum (**168 h**) → rejected. |
| `password` | string | no | Shared secret guarding the public URL (Section 5.2). |
| `domain` | string | no | Custom domain the session additionally serves (BYOD). The server verifies the client's identity owns the domain (per its domain policy) and rejects otherwise; the `registered` `url` then carries the custom host. Absent → regular `{name}` host only. |
| `policy` | object | no | Traffic policy (Section 4.5) enforced by the relay for this session's public traffic. The server compiles it at register and rejects the whole `register` when any rule, expression, or action is invalid. |

A requested name MUST match `^[a-z0-9][a-z0-9-]{0,31}$` (DNS-safe:
lowercase letters, digits, hyphens, ≤ 32 chars), MUST NOT be reserved
(Section 8.2), and MUST NOT already be taken.

Additionally the name MUST be permitted by the server's name policy for
the client's authenticated identity (Section 7.3): servers MAY reject
custom names for anonymous or unentitled clients (`name_policy` error
code) or assign a generated name instead — the assigned name is always
reported in `registered` (4.3). Servers MAY bind names permanently to
entitled identities; this is server policy, not visible on the wire. A
rejected `register` yields an `error` and close code 1008 (policy
violation).

### 4.3 `registered`

Reply: `{"type":"registered","name":"demo","url":"https://demo.xport.sh",
"expires_at":"2026-10-19T12:00:00Z"}` — `name` is the assigned name, `url`
the public address: the URL template (default `https://{name}.xport.sh`)
with `{name}` substituted for HTTP sessions, or `tcp://<host>:<port>` for
TCP sessions (Section 5.4), `expires_at` RFC 3339. The relay MAY add an
informative
`capabilities` object (`max_ttl_seconds`, `name_source`, …); clients MUST
tolerate its absence.

### 4.4 Heartbeats and lifecycle

The client SHOULD send `ping` every **30 s**; the relay answers `pong` and
closes the connection after **60 s** of read idle. `close` unregisters the
session (close code 1000). A session also ends on TTL expiry, control loss,
or relay shutdown; ending it MUST close its queued data connections.
Session state is in-memory only — a relay restart drops every session and
clients MUST re-register. Expired sessions are reaped by periodic cleanup
(default **1 min**) and on lookup.

### 4.5 Traffic policies

A `policy` object holds ngrok-style rules in two phases, evaluated by the
relay for every public request (and response) of the session. Each rule
has a `name`, up to 8 `expressions` (CEL, ANDed; `true` matches
everything), and 1–8 `actions` run in order, e.g.
`{"on_http_request":[{"name":"admin-only","expressions":["req.URL.Path.startsWith('/admin')"],"actions":[{"type":"deny","config":{"status_code":403}}]}]}`. CEL variables: `req` (`Method`, `URL.Path`, `URL.RawPath`, `URL.RawQuery`,
`Host`, `Proto`, `Headers` — canonical map of string → list), `conn`
(`ClientIP`), and `res` (`StatusCode`, `Headers`) on the response phase.
Request bodies are never exposed to expressions.

Request-phase action types: `deny` (`status_code`, `body`), `ip_restrictions`
(`allow`/`deny` CIDR lists, deny wins), `rate_limit` (`capacity`, `rate`
duration, optional `bucket_key` CEL; excess → 429), `basic_auth`
(`username`, `password`, `realm`), `redirect` (`url`, `status_code`
301/302/303/307/308), `add_headers`, `remove_headers`, `log`. Response
phase: `deny`, `add_headers`, `remove_headers`, `log`. Unknown types,
non-bool or non-compiling expressions, and policies above the caps
(**24 KiB** wire, 16 rules/phase) MUST be rejected at `register`. The
first action producing a final response (deny, redirect, rate limit, auth
challenge) ends the request — it never reaches the client. A server
without policy support rejects any `register` carrying one.

## 5. Data plane

Endpoint: `wss://<relay>/v1/data`, header `X-Session-Name: <name>` naming
the session (plus the bearer token). The relay queues the connection; for
HTTP sessions a
queued connection carries exactly one request/response pair and is then
closed (TCP sessions stream raw bytes instead — Section 5.4). The client SHOULD keep **4** standing data connections and replace
each as consumed (default reconnect backoff **500 ms**). The relay holds at
most **32** queued connections per session; one that cannot be queued
within **30 s** is refused (close code 1013). A visitor request waits at
most **10 s** (acquire timeout) for a queued connection, else gets **502**.

### 5.1 Request serialization

The relay serializes the visitor's request as an HTTP/1.1 preamble:
`METHOD <request-target> HTTP/1.1`, headers copied verbatim with `Host`
preserved, `Connection: close` set so the target's response is
self-terminating, then the body streaming uncapped. *Implementation
note*: the shipped relay bounds only the request header block (1 MiB) on
its public listener.

### 5.2 Client replay

The client parses the preamble, then: (1) connects to the session's
`target` over TCP (default port **80**; the scheme is treated as `http`);
(2) writes the request, preserving the public `Host` header and forcing
`Connection: close`; (3) pipes the raw response bytes back until the target
closes. The data connection is one-shot: both sides close after the
response.

### 5.3 Response relaying

The relay parses the response, strips hop-by-hop headers (Section 6.4),
copies the remaining headers and status to the visitor, and streams the
body arbitrarily long (large downloads, SSE) — no response write deadline.

### 5.4 TCP forwarding (`mode: "tcp"`)

For TCP sessions the relay allocates one **TCP port** from its configured
range and listens on it for the session's lifetime; the `registered` `url`
is `tcp://<advertised-host>:<port>`. The advertised host is server policy
(the operator's TCP edge hostname). Every accepted TCP connection maps to
exactly one queued data connection — the same `/v1/data` pool, queue
limits, and acquire timeout as HTTP sessions apply.

Data connections of a TCP session carry the **raw byte stream** in both
directions over binary frames: no HTTP preamble is written and no response
parsing happens. The client connects to the session's `target` (`host:port`,
no scheme) and pipes bytes until either side closes; the relay mirrors that
by piping between the visitor connection and the data connection until one
ends. Both are then closed. A client that understands `mode` therefore
knows the framing before it dials `/v1/data`.

Whether TCP sessions are offered at all, and to which identities, is
server policy (Section 7.3): servers MAY gate them behind entitlements and
reject unentitled or anonymous clients (`tcp_unavailable`). The client
SHOULD refuse to forward well-known abuse targets (e.g. remote port 25)
on its own.

## 6. Public handler

Everything outside `/v1/` and `/healthz` is public traffic, resolved as
follows.

### 6.1 Host label resolution

The session is the first DNS label of the `Host` header, lowercased, port
stripped (`demo.xport.sh:443` → `demo`). IPv6 literals are never tunnel
hosts and resolve to no session. Unknown or expired sessions get **404**
(never 410: whether a name existed is not revealed).

### 6.2 Password protection

If the session registered a `password`, the visitor MUST authenticate with
HTTP Basic auth (username ignored; the password is the shared secret,
compared in constant time). After **10** failed attempts the session
refuses further attempts for **60 s** (a correct password resets the
counter). Failures answer **401** with
`WWW-Authenticate: Basic realm="xport"`.

### 6.3 Upstream failure semantics

If no data connection arrives within the acquire timeout, or the connection
fails before a response parses, the relay answers **502** (the shipped
relay does not emit 504; slow targets hold the visitor's request open).

### 6.4 Hop-by-hop header stripping

The relay MUST strip these response headers (they describe the
client↔relay hop, not the relay↔visitor hop): `Connection`, `Keep-Alive`,
`Proxy-Authenticate`, `Proxy-Authorization`, `TE`, `Trailer`,
`Transfer-Encoding`, `Upgrade`.

## 7. Security considerations

### 7.1 TLS termination and visibility

Public HTTPS terminates at the gateway or the relay; the client↔relay
WebSockets are TLS-protected the same way, but traffic is plaintext at the
relay. **This protocol is not content-blind**: the relay operator can, in
principle, observe all tunneled traffic. Zero-knowledge forwarding is out of
scope, reserved for future work (client-side encryption with the key in the
URL fragment, which servers never see).

### 7.2 Trust boundaries

Visitor ↔ relay is unauthenticated public TLS. Relay ↔ client carries the
bearer token. Client ↔ target is plain HTTP on loopback or the LAN, trusted
by construction.

### 7.3 Client authentication

Client-facing endpoints (`/v1/control`, `/v1/data`) carry
`Authorization: Bearer <token>`; whether a token is required, and which
names and TTLs the identity may request (Section 4.2), is server policy
enforced in one of two configured modes. `token` mode compares against a
configured static token in constant time (SHA-256 digests; an empty token
disables authentication, development only). `oauth` mode validates the
token via an RFC 7662-style introspection endpoint at an account server
and MAY additionally accept tokenless requests as anonymous,
entitlement-free clients. The wire format is identical in both modes —
clients never learn which mode a relay runs.

### 7.4 Brute-force mitigations

Session passwords compare in constant time with per-session lockout
(Section 5.2). Bearer tokens are high-entropy and never echoed.
Server-assigned names are unguessable; their length is server policy
(default 5 chars from a 32-symbol alphabet, longer for anonymous tiers).

### 7.5 TCP considerations

TCP sessions expose raw, unauthenticated protocols to the public
internet (databases, SSH, …). Operators SHOULD gate them behind
entitlements, keep the allocated port range small and monitored, and
expect scanning traffic on it. Because no HTTP layer exists, neither
password protection nor traffic policies apply (Section 4.2); a relay
MUST NOT pretend otherwise. Clients SHOULD block forwarding to
well-known abuse ports (SMTP 25/465/587 at minimum) before dialing the
target.

### 7.6 Limits (defaults)

| Limit | Value |
| ----- | ----- |
| Default / maximum session TTL | 24 h / 168 h |
| Control read idle / register timeout / ping interval | 60 s / 30 s / 30 s |
| Standing data connections per session | 4 |
| Per-session data queue depth | 32 |
| Data queue wait / visitor acquire timeout | 30 s / 10 s |
| Public request header block | 1 MiB |
| Expired-session cleanup interval | 1 min |
| Password failures before 60 s lockout | 10 |
| TCP port range per relay | server policy (default 12000–12999) |

## 8. IANA-style registries

### 8.1 WebSocket close codes

| Code | When |
| ---- | ---- |
| 1000 | Graceful close after a `close` message or finished data connection |
| 1006 | Abnormal client-side close |
| 1008 | Rejected registration (late/invalid/reserved/taken name, `name_policy`, TTL over maximum, invalid policy) |
| 1011 / 1013 | Relay ended the control session / data connection refused (session saturated or gone, queue wait exceeded) |

### 8.2 Other registries

- **Control message types** (Section 4.1): `register`, `registered`,
  `error`, `ping`, `pong`, `close`.
- **Reserved host labels**: `www`, `api`, `docs`, `relay`, `status`, `app`
  — infrastructure subdomains of the operator's public domain.
- **Registered header names**: `Authorization` (bearer), `X-Session-Name`
  (data-plane session binding), `WWW-Authenticate` (401 challenges),
  `Host` (tunnel addressing).
- **Error codes** (the `code` field of an `error` message, Section 4.1):
  `late_register`, `invalid_name`, `name_taken`, `name_policy`,
  `ttl_exceeded`, `invalid_target`, `unauthorized`, `tcp_unavailable`
  (TCP sessions not offered here, or not for this identity). Unknown codes
  MUST be treated like a plain `error` message.

## 9. Versioning and extensibility

There is no handshake negotiation; servers MAY advertise informative
capabilities in `registered` (Section 4.3), and clients MUST tolerate
their absence. Changing message types, headers, or wire semantics
requires a new RFC (incompatible ones supersede this one). Relays SHOULD
accept older clients for one major revision after a successor RFC is
published.

## 10. Sequence diagram

```text
client                        relay                      visitor
  |-- WS /v1/control + Bearer -->|
  |-- {"type":"register",...}--->|
  |<-- {"type":"registered"}-----|
  |-- WS /v1/data (x4) + X-Session-Name
  |== standby pool queued ======>|
  |                              |<---- GET /api/demo ------|
  |<== HTTP/1.1 preamble =========|
  |--- replay → localhost:3000 → response
  |== response bytes ===========>|----- 200 OK + body ----->|
```