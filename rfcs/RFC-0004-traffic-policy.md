```
RFC:           0004
Title:         Traffic Policy Extension
Author:        Sascha Klein <akyroslabs@gmail.com>
Status:        Stable
Updates:       RFC-0001
Supersedes:    none
Superseded-by: none
```

# RFC-0004 — Traffic Policy Extension

## 1. Introduction

This document extends RFC-0001 with **per-session traffic policies**:
ngrok-style CEL rule sets the relay enforces on a session's public
traffic before (and after) it reaches the client. It defines the
`policy` register field and the evaluation semantics; the transport,
control plane, and session lifecycle are inherited unchanged from
RFC-0001. The key words `MUST`, `MUST NOT`, `SHOULD`, `SHOULD NOT`,
and `MAY` are to be interpreted as described in RFC 2119.

## 2. The `policy` field

`register` (RFC-0001, Section 4.2) carries an optional `policy` object
holding rules in two phases, evaluated by the relay for every public
request (and response) of the session. Each rule has a `name`, up to 8
`expressions` (CEL, ANDed; `true` matches everything), and 1–8 `actions`
run in order, e.g.

```json
{"on_http_request":[{"name":"admin-only","expressions":["req.URL.Path.startsWith('/admin')"],"actions":[{"type":"deny","config":{"status_code":403}}]}]}
```

A server compiles the policy at `register` and rejects the whole
`register` when any rule, expression, or action is invalid; a server
without policy support rejects any `register` carrying one. TCP sessions
(RFC-0003) MUST NOT carry a policy — there is no HTTP layer to inspect.

## 3. Expressions

CEL variables:

| Variable | Fields |
| -------- | ------ |
| `req` | `Method`, `URL.Path`, `URL.RawPath`, `URL.RawQuery`, `Host`, `Proto`, `Headers` (canonical map of string → list) |
| `conn` | `ClientIP` (resolved through the trusted edge) |
| `res` (response phase only) | `StatusCode`, `Headers` |

Request bodies are never exposed to expressions.

## 4. Actions

Request phase: `deny` (`status_code`, `body`), `ip_restrictions`
(`allow`/`deny` CIDR lists, deny wins), `rate_limit` (`capacity`, `rate`
duration, optional `bucket_key` CEL; excess → 429 with Retry-After),
`basic_auth` (`username`, `password`, `realm`), `redirect` (`url`,
`status_code` 301/302/303/307/308), `custom_response` (`status_code`
100–599, `content_type`, `body`, optional `headers` — the policy answers
the request itself, nothing reaches the client), `url_rewrite`
(`from`/`to` path-prefix replacement before tunneling, e.g. strip a
`/api` prefix), `add_headers`, `remove_headers`, `log` (logs the match,
never the content). Response phase: `deny` (replaces status/body),
`add_headers`, `remove_headers`, `log`.

Actions run in order; the first one that produces a final response
(deny, redirect, rate limit, auth challenge) ends the request — it
never reaches the client. The response phase runs on the upstream
response and may mutate it (headers, status, body) before it reaches
the visitor.

## 5. Limits

Wire cap **24 KiB**, at most 16 rules per phase, 8 expressions and 8
actions per rule, 16 headers per header action, and a CEL evaluation
cost cap. Policies above any cap MUST be rejected at `register`
(fail-closed).
