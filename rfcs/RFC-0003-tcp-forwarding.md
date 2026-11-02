```
RFC:           0003
Title:         TCP Forwarding Extension
Author:        Sascha Klein <akyroslabs@gmail.com>
Status:        Stable
Updates:       RFC-0001
Supersedes:    none
Superseded-by: none
```

# RFC-0003 — TCP Forwarding Extension

## 1. Introduction

This document extends RFC-0001 with **raw TCP forwarding**: sessions
that relay arbitrary byte streams — databases, Kafka, gRPC, WebSockets,
SSH — instead of HTTP. It defines the `mode` register field and the TCP
data-plane semantics; everything else (transport, control plane, data
connection pool, session lifecycle) is inherited unchanged from
RFC-0001. The key words `MUST`, `MUST NOT`, `SHOULD`, `SHOULD NOT`, and
`MAY` are to be interpreted as described in RFC 2119.

## 2. The `mode` field

`register` (RFC-0001, Section 4.2) carries an optional `mode`:

| Value | Meaning |
| ----- | ------- |
| absent / `"http"` | HTTP tunneling (RFC-0001, Section 5) — the default |
| `"tcp"` | Raw TCP forwarding (this document) |

Any other value MUST be rejected. Servers without TCP support reject
`"tcp"` with the `tcp_unavailable` error (RFC-0001, Section 8.2).

With `mode: "tcp"` the fields `domain`, `password`, and `policy` MUST
be absent from the same `register` — they are HTTP concepts (custom
hosts, Basic auth, HTTP request rules) and a server rejects their
combination with a TCP session. The `target` MUST be `host:port`
(scheme-less); anything else is an `invalid_target` rejection.

## 3. Addressing and reply

The relay allocates one **TCP port** from its configured range (server
policy; the shipped default is 12000–12999) and listens on it for the
session's lifetime. The `registered` reply carries the public address in
`url` as `tcp://<advertised-host>:<port>`. The advertised host is server
policy (the operator's TCP edge hostname, e.g. `tcp.xport.sh`).

The port is bound to the session: it MUST be released on unregister,
TTL expiry, and cleanup, and MUST NOT outlive the session.

## 4. Data plane

TCP sessions use the **same** `/v1/data` endpoint, queue limits, and
acquire timeout as HTTP sessions (RFC-0001, Section 5). The difference
is framing: the relay writes **no HTTP preamble** — every accepted TCP
connection maps to exactly one queued data connection and both sides
pipe raw bytes until either direction ends, at which point both MUST be
closed (data connections are one-shot; the client replaces each consumed
one). The client connects to the session's `target` over TCP and
mirrors the same rule. A client therefore knows the framing before it
dials `/v1/data`, from the `mode` it registered.

Neither passwords nor traffic policies apply: there is no HTTP layer to
gate or inspect. A relay MUST NOT pretend otherwise.

## 5. Entitlements and abuse

Whether TCP sessions are offered, and to which identities, is server
policy (RFC-0001, Section 7.3): servers MAY gate them behind
entitlements (the hosted xPort service requires a paid plan; token-mode
self-hosted relays offer them freely) and reject unentitled or anonymous
clients with `tcp_unavailable`.

TCP sessions expose raw, unauthenticated protocols to the public
internet. Operators SHOULD keep the allocated port range small and
monitored and expect scanning traffic on it. Clients SHOULD refuse to
forward well-known abuse targets — SMTP port 25 at minimum — before
dialing the target, so a tunneled machine cannot become an open relay.

## 6. Registries

- **Error codes** (RFC-0001, Section 8.2): `tcp_unavailable`,
  `invalid_target` (RFC-0001, Section 8.2).
- **URL schemes**: `https` (RFC-0001) and `tcp` (this document) in the
  `registered` `url`.
- **TCP port range**: server policy, announced out of band (the shipped
  default is 12000–12999).
