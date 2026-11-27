<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://cdn.xport.dev/logo/xport_logo_w.png">
  <img alt="xPort logo" src="https://cdn.xport.dev/logo/xport_logo.png" height="60">
</picture>

# xPort Protocol Specifications

*Developed and maintained by HostAtlas Technologies LLC, an Akyros Labs subsidiary.*

This repository is the **normative specification** of the protocols spoken by
the [xPort](https://xport.dev) tunneling stack: the wire protocol between the
CLI client and the relay, and the signed release update manifest served to
self-updating clients.

The specifications describe what the shipped implementation does. They are
written to be implementable from scratch: exact message formats, wire
semantics, timeouts, and defaults are all normative.

The implementation repositories are:

| Repository | Role |
| ---------- | ---- |
| [xport-dev/xport-relay](https://github.com/xport-dev/xport-relay) | The relay server (public edge, control plane, data plane) |
| [xport-dev/xport-gateway](https://github.com/xport-dev/xport-gateway) | The public edge that routes `*.xport.sh` traffic to relays |

The CLI client is proprietary; RFC-0001 specifies the complete wire
protocol between it and the relay.

> The original design spec for the tunnel protocol lives in the documentation
> site and is a **decision record, not a description of shipped behaviour**.
> Where it disagrees with RFC-0001, RFC-0001 wins.

## Index of RFCs

| RFC | Title | Status |
| --- | ----- | ------ |
| [RFC-0001](rfcs/RFC-0001-tunnel-protocol.md) | xPort Tunnel Protocol | Stable |
| [RFC-0002](rfcs/RFC-0002-update-manifest.md) | Release Update Manifest | Stable |
| [RFC-0003](rfcs/RFC-0003-tcp-forwarding.md) | TCP Forwarding Extension | Stable |
| [RFC-0004](rfcs/RFC-0004-traffic-policy.md) | Traffic Policy Extension | Stable |

### Status meanings

| Status | Meaning |
| ------ | ------- |
| Draft | Work in progress; no implementation commitment; text may change without notice. |
| Proposed | Complete and ready for review; implementers SHOULD NOT ship against it yet. |
| Stable | Matches a shipped implementation; breaking changes require a new RFC that supersedes it. |
| Superseded | Retained for the historical record; the superseding RFC is authoritative. |

## How to propose changes

The process is documented in [CONTRIBUTING.md](CONTRIBUTING.md). In short:
fork, copy [templates/rfc-template.md](templates/rfc-template.md), open a PR,
discuss, and let a maintainer move the document through the status table.

## License

Business Source License 1.1 — see [LICENSE](LICENSE). Change date is four
years from publication of each version; the change license is the
Apache License 2.0. Implementing these specifications in production is
explicitly permitted (Additional Use Grant).

Copyright (c) 2026 HostAtlas Technologies LLC, an Akyros Labs subsidiary.
