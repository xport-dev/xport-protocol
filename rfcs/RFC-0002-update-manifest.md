```
RFC:           0002
Title:         Release Update Manifest
Author:        Sascha Klein <akyroslabs@gmail.com>
Status:        Stable
Updates:       none
Supersedes:    none
Superseded-by: none
```

# RFC-0002 — Release Update Manifest

## 1. Introduction

This document specifies `version.json`, the signed release feed the xPort
CLI (`xport-dev/xport-cli`) fetches to discover, download, and verify
self-updates. The feed is published to a static object-storage bucket
(default `https://releases.xport.dev`, manifest at `/version.json`) by the
release pipeline (`tools/releaselayout`, `tools/signrelease`, and
`scripts/publish-r2.sh` in the CLI repository). This text is normative for
the shipped implementation.

## 2. Conventions

The key words `MUST`, `MUST NOT`, `SHOULD`, `SHOULD NOT`, and `MAY` in this
document are to be interpreted as described in RFC 2119.

## 3. Bucket layout

The bucket root holds, per release tag and under a moving `latest/` path:

```text
<bucket>/
  version.json                     the manifest (Section 4)
  install.sh, install.ps1          install scripts (out of scope here)
  skills/xport/SKILL.md            agent skill (out of scope here)
  v<semver>/                       immutable version directory
    xport-<goos>-<goarch>[.exe]    release binaries
    checksums.txt                  sha256 sums of the binaries (Section 5)
    checksums.txt.sig              Ed25519 signature over checksums.txt
  latest/                          mirror of the version directory
```

The `latest/` mirror contains the same files as the tag directory and lets
scripts always fetch the newest build; `version.json` points at tag paths
for binaries but exposes `latest/` URLs too (Section 4). Secondary builds
(e.g. `xport-mcp`) are published as plain files in the tag and `latest/`
directories but never appear in the `platforms` map (Section 4).

## 4. The manifest: `version.json`

`version.json` is a single UTF-8 JSON object. Example (abridged):

```json
{
  "name": "xport",
  "version": "v0.1.0",
  "released_at": "2026-10-19T12:00:00Z",
  "repo": "https://github.com/xport-dev/xport-cli",
  "install": "curl -fsSL https://releases.xport.dev/install.sh | sh",
  "platforms": {"linux/amd64": "https://releases.xport.dev/v0.1.0/xport-linux-amd64"},
  "checksums": "https://releases.xport.dev/v0.1.0/checksums.txt",
  "signature": "https://releases.xport.dev/v0.1.0/checksums.txt.sig",
  "latest": {"linux/amd64": "https://releases.xport.dev/latest/xport-linux-amd64", "checksums": ".../latest/checksums.txt", "signature": ".../latest/checksums.txt.sig"}
}
```

| Field | Type | Required | Meaning |
| ----- | ---- | -------- | ------- |
| `name` | string | yes | Project name (GoReleaser `project_name`), e.g. `xport`. |
| `version` | string | yes | Release tag, e.g. `v0.1.0`. MUST be a valid semantic version; a leading `v` is optional for parsers that normalize. |
| `released_at` | string | yes | Publication time, RFC 3339, truncated to whole seconds, UTC. |
| `repo` | string | yes | Source repository URL. |
| `install` | string | yes | One-line shell install command (references the bucket's `install.sh`). |
| `platforms` | object | yes | Maps `<goos>/<goarch>` (e.g. `linux/amd64`, `windows/arm64`) to the absolute URL of that platform's main binary under the **tag** directory. MUST NOT be empty. |
| `checksums` | string | yes | Absolute URL of the tag directory's `checksums.txt`. |
| `signature` | string | yes | Absolute URL of the tag directory's `checksums.txt.sig`. |
| `latest` | object | yes | Mirrors every `platforms` key under the `latest/` path, plus `checksums` and `signature` keys naming the `latest/` copies. |

A manifest is **incomplete** — and a client MUST reject it — when `version`
is not a valid semantic version, `platforms` is empty, or `checksums` or
`signature` is empty.

## 5. `checksums.txt`

`checksums.txt` is the exact output format of `sha256sum`, one line per
published binary:

```text
<64 lowercase hex chars>  <file name>
<64 lowercase hex chars> *<file name>
```

The separator between digest and name is two spaces; GNU `sha256sum`'s
binary marker (`*`) before the name, when present, is stripped by parsers.
Blank lines are ignored. The digest MUST be 64 lowercase hexadecimal
characters; anything else makes the file malformed.

## 6. Signature: `checksums.txt.sig`

The signature is a detached **Ed25519** signature computed over the exact
bytes of `checksums.txt`, base64-encoded (standard alphabet, padding), as a
single line terminated by `\n`. The signed file is the tag directory's
`checksums.txt`; the same signature is mirrored into `latest/`.

## 7. Key distribution

The Ed25519 public key is compiled into every released binary
(`internal/update/release.pub`, base64-encoded 32-byte key, embedded at
build time). The private key lives only in the CI secret used by
`signrelease sign` and an offline backup; it never enters the repository.
Key rotation therefore requires a new binary release — a property clients
can rely on: the key that verifies release N is itself pinned by the trust
decision made when release N-1 (or the original install) was accepted.

## 8. Client verification algorithm

Given a manifest, the compiled-in public key, and the client's
`<goos>/<goarch>`:

1. **Fetch** `checksums` and `signature` (absolute URLs from the manifest).
   Bound every response (manifest included) to **256 MiB**.
2. **Verify the signature**: base64-decode the signature; it MUST decode to
   exactly 64 bytes and MUST verify under Ed25519 over the checksum file
   bytes. Any failure aborts with a signature error — nothing is installed.
3. **Parse** `checksums.txt` (Section 5) and look up the basename of the
   platform's binary URL. A binary not listed in the signed checksums
   MUST abort the update.
4. **Fetch** the binary from its `platforms[goos/goarch]` URL.
5. **Verify the checksum**: SHA-256 of the downloaded bytes MUST equal the
   listed digest, compared in constant time.
6. Only after every check passes MAY the client write the binary to disk —
   to a fresh temp file, mode `0755`, next to the running executable.
7. **Install**: the client SHOULD then swap the running binary itself —
   on POSIX by renaming the temp file over the executable (allowed while
   it runs; the process keeps its old inode, new invocations get the new
   image), on Windows via a detached helper of the client's own binary
   that retries the rename until the parent exits and the OS releases the
   lock. The previous binary SHOULD be kept as `<path>.bak-<version>`.
   When the install directory is not writable, the client MUST keep the
   verified temp file and tell the user how to install it (e.g.
   `sudo install <path> /usr/local/bin/xport`) instead of failing silently.

Clients SHOULD send the `User-Agent: xport-updater` header on feed
requests. A release is **newer** than the running version only when both
versions parse as semantic versions and the candidate compares greater.

## 9. Publishing requirements

- **Immutability**: a published tag directory MUST never change. The
  publisher MUST refuse to upload a tag whose `checksums.txt` already exists
  in the bucket.
- **Upload order**: upload the tag directory first, then `latest/`, then
  the install scripts and skill, and `version.json` **last**. Clients must
  never observe a manifest pointing at files that are not uploaded yet.
- **Cache control**: tag directories are served with
  `Cache-Control: public, max-age=31536000, immutable`; `latest/` and the
  install scripts with `max-age=300`; `version.json` with `max-age=60`.
  Parsers SHOULD tolerate caches holding any of these for up to the stated
  maxima.
- **Completeness**: the publisher MUST NOT upload `version.json` unless the
  tag directory contains at least one platform binary, `checksums.txt`, and
  `checksums.txt.sig`.

## 10. Security considerations

**Trust model.** Clients trust the compiled-in Ed25519 key, not the
transport or the storage provider: every byte installed is covered by a
signed checksum. Plain HTTP, a compromised CDN edge, or a mirror holding
stale files can at worst cause a fetch failure, never a successful install
of attacker-chosen bytes — assuming the signing key is intact.

**Rollback.** The manifest names no minimum version and the protocol pins
no anti-rollback counter. A mirror serving an old-but-valid signed release
could induce a downgrade. Mitigations are operational: tag immutability
keeps valid old signatures available, so rollback protection must come from
out-of-band version awareness (the client only ever moves to a semantically
**newer** version) — operators SHOULD treat downgrade prompts as suspicious.

**Key compromise.** A leaked signing key lets an attacker publish
valid-looking releases to any mirror the client is pointed at. Recovery
requires shipping a new binary with a new compiled-in key, which itself
must be distributed through a trusted channel; there is no in-band
revocation mechanism.

**Manifest integrity.** The manifest itself is unsigned. A modified
manifest can point at arbitrary `checksums`/`signature`/binary URLs, but the
signature and checksum steps (Section 8) still gate installation, so the
worst outcome is denial of service, not code execution. Operators SHOULD
nonetheless serve the bucket over HTTPS only.

**Size limits.** The 256 MiB download bound protects against unbounded
memory use; binaries are a few MiB in practice.

## 11. Versioning and extensibility

New manifest fields MAY be added at any time; parsers MUST ignore unknown
fields. Changing the meaning of existing fields, the checksum line format,
or the signature scheme requires a new RFC superseding this one.
