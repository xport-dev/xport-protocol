# Contributing

Thank you for helping improve the Xport protocol specifications. This
repository holds normative documents: precision matters more than prose.

## The RFC process

1. **Fork and branch.** Create a branch named `rfc-NNNN-short-title`.
2. **Copy the template.** Start from [templates/rfc-template.md](templates/rfc-template.md).
   Pick the next free RFC number (four digits, zero-padded).
3. **Write the proposal.** Describe the protocol as it should be, in RFC 2119
   language, with exact wire formats. If it describes existing behaviour, say
   so and point at the implementing code.
4. **Open a PR.** The PR is the discussion venue. Maintainers and
   implementers review for correctness, implementability, and consistency with
   existing RFCs.
5. **Status transitions.** A maintainer moves the document through the states
   below by editing its status line:
   - *Draft* (at PR open) — may change freely during review.
   - *Proposed* (at merge) — merged into `rfcs/`; open for implementation
     feedback; minor errata allowed by follow-up PR.
   - *Stable* — declared when at least one implementation ships the protocol
     as written. Normative. Errata only; any incompatible change requires a
     new RFC that marks this one *Superseded*.
   - *Superseded* — the document stays in place with a pointer to the
     replacement RFC.

## Style guide

- **RFC 2119 keywords** — `MUST`, `MUST NOT`, `SHOULD`, `SHOULD NOT`, `MAY`
  appear in uppercase only when normative. Do not use "must" casually.
- **Numbered sections** — decimal outline (`1.`, `1.1`, `2.` …), classic RFC
  structure. Section 1 is the introduction.
- **No dates in normative text** — do not write "as of 2026" or "currently" in
  requirements. Dates belong in the document header and in change logs.
- **Exactness** — message names, header names, JSON field names, and values
  are code-formatted (backticks). Defaults are stated with their units
  (`30 s`, `24 h`, `4`).
- **ASCII diagrams** — sequence and wire diagrams use ASCII art inside fenced
  code blocks, never images.
- **Implementation notes** — when the shipped code is intentionally looser
  than the normative text (or vice versa), flag it explicitly with an
  *Implementation note* paragraph rather than silently choosing one.
- **File size** — each document is at most 300 lines. Split a growing RFC
  into a directory with numbered parts and a master index.

## Reviews

Every PR needs one maintainer approval. Protocol changes that alter `Stable`
behaviour need an RFC superseding the old one; review then covers both
documents together.

## License

By contributing you agree that your contributions are licensed under the
repository's [LICENSE](../LICENSE) (BSL 1.1, change license GPL-3.0-or-later).
