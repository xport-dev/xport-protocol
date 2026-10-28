```
RFC:           0001
Title:         Xport Tunnel Protocol
Author:        Sascha Klein <akyroslabs@gmail.com>
Status:        Stable
Supersedes:    none
Superseded-by: none
```

# RFC-0001 — Xport Tunnel Protocol

## 1. Introduction

This document specifies the Xport tunnel protocol: how the Xport CLI client
connects a local service to a public URL served by the Xport relay. It is
spoken between the client (`xport-dev/xport-cli`) and the relay
(`xport-dev/xport-relay`). This text is normative for the shipped
implementation; where the implementation is intentionally looser, an
*Implementation note* says so.

### 1.1 Terminology

| Term | Meaning |
| ---- | ------- |
| relay | Public server accepting client connections, resolving host labels to sessions, bridging tunneled traffic. |
| client | The CLI program running on the developer's machine. |
| session | One registered tunnel: a public name bound to a local target for a bounded lifetime. |
| host label | First DNS label of the public host name; the session name (`demo.xport.sh` → `demo`). |
| control connection | Long-lived client→relay WebSocket per session carrying JSON registration and heartbeat messages. |
| data connection | Client→relay WebSocket standing by to carry exactly one HTTP request/response pair, then retired. |
| visitor | Public HTTP client (browser, API consumer) hitting the session's URL. |
| gateway | Optional edge in front of the relay terminating public TLS and routing by host name; the relay does this itself when absent. |

## 2. Conventions

The key words `MUST`, `MUST NOT`, `SHOULD`, `SHOULD NOT`, and `MAY` in this
document are to be interpreted as described in RFC 2119.

## 3. Architecture

All connections are client-initiated: the client (typically behind NAT)
dials the relay; the relay never dials out. Three planes exist: a **control
plane** (`/v1/control`) for registration, heartbeats, and teardown; a
**data plane** (`/v1/data`) of standing connections the client opens and the
relay consumes one request each; and a **public plane** (`/`) serving
visitor HTTP traffic routed by host label.

```text
visitor ──HTTPS──> gateway? ──> relay ──WS(data)──> client ──HTTP──> target
                        ▲              ▲──WS(control)──┘
```

## 4. Transport

Both planes use WebSocket (RFC 6455) over TLS (`wss`); client-facing
endpoints additionally authenticate with a bearer token (Section 8.3).
Control messages are JSON documents, one per **text** frame. Data
connections carry a raw byte stream over **binary** frames: each write is
one binary message, reads concatenate binary payloads, incoming text frames
are ignored. No message-level framing exists beyond this — HTTP semantics
(Section 6) delimit the stream.

The relay MAY accept `ws://` (unencrypted) for development; production
relays MUST terminate TLS at the gateway or at the relay itself.

## 5. Control plane

Endpoint: `wss://<relay>/v1/control`. The first message on a newly opened
control connection MUST be `register`, arriving within **30 s** (register
timeout); otherwise the relay rejects the connection. Each message is one
JSON text frame with a `type` discriminator; unknown types are ignored.

### 5.1 Messages

| Type | Direction | Meaning |
| ---- | --------- | ------- |
| `register` | client → relay | Request a session (Section 5.2) |
| `registered` | relay → client | Session granted (Section 5.3) |
| `error` | relay → client | Registration rejected; carries `error` (human-readable) |
| `ping` | client → relay | Heartbeat |
| `pong` | relay → client | Heartbeat reply |
| `close` | client → relay | Graceful teardown of this session |

### 5.2 `register`

```json
{"type":"register","name":"demo","target":"http://localhost:3000","expires":"30m","password":"optional-shared-secret"}
```

| Field | Type | Required | Meaning |
| ----- | ---- | -------- | ------- |
| `type` | string | yes | Constant `register`. |
| `name` | string | no | Requested host label. Absent → server assigns a random 5-char Crockford base32 ID (`0-9 a-v` minus `i`,`l`,`u`; 32 symbols). |
| `target` | string | no | Local service URL the client replays to, e.g. `http://localhost:3000`. |
| `expires` | string | no | Requested lifetime as a duration string (`30m`, `2h`). Absent → default **24 h**; above the maximum (**168 h**) → rejected. |
| `password` | string | no | Shared secret guarding the public URL (Section 7.2). |

A requested name MUST match `^[a-z0-9][a-z0-9-]{0,31}$` (DNS-safe:
lowercase letters, digits, hyphens, ≤ 32 chars), MUST NOT be reserved
(Section 9.2), and MUST NOT already be taken. A rejected `register` yields
an `error` message and a close with code 1008 (policy violation).

### 5.3 `registered`

Reply: `{"type":"registered","name":"demo","url":"https://demo.xport.sh",
"expires_at":"2026-10-19T12:00:00Z"}` — `name` is the assigned name, `url`
is the relay's public URL template (default `https://{name}.xport.sh`) with
`{name}` substituted, `expires_at` RFC 3339.

### 5.4 Heartbeats and lifecycle

The client SHOULD send `ping` every **30 s**; the relay answers `pong` and
closes the connection if no message arrives within **60 s** (read idle
timeout). Sending `close` unregisters the session and closes with code 1000.
A session ends when its TTL expires, the control connection is lost (either
side), the client sends `close`, or the relay shuts down; ending a session
MUST close all of its queued data connections. Session state is in-memory
only — a relay restart drops every session and clients MUST re-register.
Expired sessions are reaped by periodic cleanup (default **1 min**) and on
lookup.

## 6. Data plane

Endpoint: `wss://<relay>/v1/data`, header `X-Session-Name: <name>` naming
the session (plus the bearer token). The relay queues the connection on that
session; a queued connection carries exactly one request/response pair and
is then closed. The client SHOULD keep **4** standing data connections per
session and replace each as it is consumed (default reconnect backoff
**500 ms**).

The relay holds at most **32** queued data connections per session (queue
depth). A connection that cannot be queued within **30 s** (queue wait) is
refused with close code 1013 (try again later). When a visitor request
arrives, the relay waits at most **10 s** (acquire timeout) for a queued
data connection; on timeout it answers the visitor **502**.

### 6.1 Request serialization

The relay serializes the visitor's request as an HTTP/1.1 preamble:

```http
POST /api/items HTTP/1.1
Host: demo.xport.sh
Content-Type: application/json
Connection: close

{"name":"example"}
```

The request line is `METHOD <request-target> HTTP/1.1`. Headers are copied
verbatim; the `Host` header is preserved; the relay sets `Connection:
close` so the target's response is self-terminating. The request body
follows the blank line and is streamed without a size cap.

*Implementation note*: the shipped relay bounds only the request header
block (1 MiB) on its public listener; bodies stream unbounded.

### 6.2 Client replay

The client reads the preamble with an HTTP/1.1 request parser, then:
(1) connects to the session's `target` over TCP (default port **80** when
the URL names none; the scheme is treated as `http`); (2) writes the
request to the target, preserving the public `Host` header and forcing
`Connection: close`; (3) pipes the raw response bytes — status line,
headers, body — back until the target closes the connection. The data
connection is one-shot: both sides close it after the response.

### 6.3 Response relaying

The relay parses the response with an HTTP/1.1 response parser, strips
hop-by-hop headers (Section 7.4), copies the remaining headers and the
status code to the visitor, and streams the body for arbitrarily long
(large downloads, SSE); the relay imposes no response write deadline.

## 7. Public handler

Everything on the relay outside `/v1/` and `/healthz` is public traffic.

### 7.1 Host label resolution

The session is the first DNS label of the `Host` header, lowercased, port
stripped (`demo.xport.sh:443` → `demo`). IPv6 literals — bracketed
(`[::1]:8080`) or raw (`2001:db8::1`) — are never tunnel hosts and resolve
to no session. Unknown or expired sessions get **404** (never 410: whether
a name existed is not revealed).

### 7.2 Password protection

If the session registered a `password`, the visitor MUST authenticate with
HTTP Basic auth. The Basic username is ignored; the password is the shared
secret, compared in constant time. After **10** consecutive failed attempts
the session refuses further attempts for **60 s** (lockout); a correct
password resets the counter. On failure the relay answers **401** with
`WWW-Authenticate: Basic realm="xport"`.

### 7.3 Upstream failure semantics

If no data connection arrives within the acquire timeout, or the connection
fails before a response parses, the relay answers **502**. The shipped relay
does not emit 504; slow targets hold the visitor's request open.

### 7.4 Hop-by-hop header stripping

The relay MUST strip these response headers before copying to the visitor
(they describe the client↔relay hop, not the relay↔visitor hop):
`Connection`, `Keep-Alive`, `Proxy-Authenticate`, `Proxy-Authorization`,
`TE`, `Trailer`, `Transfer-Encoding`, `Upgrade`.

## 8. Security considerations

### 8.1 TLS termination and visibility

Public HTTPS terminates at the gateway or the relay; the client↔relay
WebSockets are TLS-protected the same way. Traffic is plaintext at the
relay. **This protocol is not content-blind**: the relay operator can, in
principle, observe all tunneled traffic. Zero-knowledge forwarding is out of
scope and reserved for future work (e.g. client-encrypted file shares where
the key travels in the URL fragment, which servers never see).

### 8.2 Trust boundaries

Visitor ↔ relay is unauthenticated public TLS. Relay ↔ client requires the
bearer token. Client ↔ target is plain HTTP on loopback or the local
network, trusted by construction.

### 8.3 Client authentication

Client-facing endpoints (`/v1/control`, `/v1/data`) require
`Authorization: Bearer <token>` when the relay is configured with a token;
comparison is constant-time over SHA-256 digests. An empty token disables
authentication (development only).

### 8.4 Brute-force mitigations

Session passwords have constant-time comparison and per-session lockout
(Section 7.2). Bearer tokens are high-entropy and never echoed. Server-
assigned names are unguessable (5 chars from a 32-symbol alphabet).

### 8.5 Limits (defaults)

| Limit | Value |
| ----- | ----- |
| Default / maximum session TTL | 24 h / 168 h |
| Control read idle / register timeout | 60 s / 30 s |
| Client ping interval | 30 s |
| Standing data connections per session | 4 |
| Per-session data queue depth | 32 |
| Data queue wait / visitor acquire timeout | 30 s / 10 s |
| Public request header block | 1 MiB |
| Expired-session cleanup interval | 1 min |
| Password failures before 60 s lockout | 10 |

## 9. IANA-style registries

### 9.1 WebSocket close codes

| Code | When |
| ---- | ---- |
| 1000 | Graceful close after a `close` message or finished data connection |
| 1006 | Abnormal client-side close |
| 1008 | Rejected registration (late `register`, invalid name, name taken, `expires` over the maximum) |
| 1011 | Relay ended the control session |
| 1013 | Data connection refused: session saturated or gone (queue wait exceeded) |

### 9.2 Other registries

- **Control message types** (Section 5.1): `register`, `registered`,
  `error`, `ping`, `pong`, `close`.
- **Reserved host labels**: `www`, `api`, `docs`, `relay`, `status`, `app`
  — infrastructure or documentation subdomains of the operator's public
  domain; never registrable.
- **Registered header names**: `Authorization` (bearer, client-facing
  endpoints), `X-Session-Name` (data-plane session binding),
  `WWW-Authenticate` (401 challenges), `Host` (tunnel addressing).

## 10. Versioning and extensibility

There is no capability negotiation. Adding or changing control message
types, headers, or wire semantics requires a new RFC; if incompatible, it
supersedes this one. Relay deployments SHOULD accept older clients for at
least one major protocol revision after a successor RFC is published.

## 11. Sequence diagram

```text
client                        relay                      visitor
  |-- WS /v1/control + Bearer -->|
  |-- {"type":"register",...}--->|
  |<-- {"type":"registered"}-----|
  |-- WS /v1/data (x4) + X-Session-Name
  |== standby pool queued ======>|
  |                              |<---- GET /api/demo ------|
  |<== HTTP/1.1 preamble =========|  (one data conn consumed)
  |--- replay to localhost:3000  |
  |<-- raw HTTP response --------|
  |== response bytes ===========>|----- 200 OK + body ----->|
  |-- WS /v1/data (replacement)  |
  |-- {"type":"ping"} ---------->|  (every 30 s)
  |<-- {"type":"pong"} ----------|
  |-- {"type":"close"} --------->|  session unregistered
```