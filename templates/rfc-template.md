# RFC Template

Copy this file to `rfcs/RFC-NNNN-short-title.md` and replace the placeholders.
Keep documents under 300 lines; see CONTRIBUTING.md for the full process and
style guide.

---

```
RFC:           NNNN
Title:         <Protocol Name>
Author:        <Name <email>>
Status:        Draft
Updates:       <RFC number this document extends, or "none">
Supersedes:    <RFC number, or "none">
Superseded-by: <RFC number, or "none">
```

# RFC-NNNN — <Protocol Name>

## 1. Introduction

One or two paragraphs: what this protocol is for, who speaks it, and what
problem it solves. Name the implementing repositories if it is already
shipped.

### 1.1 Terminology

Definitions for every domain term used normatively below. If a term is taken
from another RFC, cite it instead of redefining.

## 2. Conventions

The key words `MUST`, `MUST NOT`, `SHOULD`, `SHOULD NOT`, and `MAY` in this
document are to be interpreted as described in RFC 2119.

## 3. <Next section>

Normative protocol description. Exact wire formats, message tables, state
machines, and ASCII sequence diagrams live here.

| Field | Type | Required | Meaning |
| ----- | ---- | -------- | ------- |

## Security considerations

Threat model, trust boundaries, what the protocol does *not* protect, and the
limits an implementation SHOULD enforce.

## IANA-style registries

Machine-readable lists this RFC defines (message types, names, header names,
codes). One table per registry.

## Versioning and extensibility

How the protocol evolves: what requires a new RFC, what is ignored when
unknown, how incompatible changes are signaled.

## References

- RFC 2119 — Key words for use in RFCs to Indicate Requirement Levels
- Other RFCs in this repository
