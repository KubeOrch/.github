# Compatibility manifest v1

This directory defines a local verification contract for an explicitly declared
release set. It does not contain a published release, a trusted release key, or
an assertion that today's repository heads and released artifacts are compatible.
The implementation is `orchcli release verify` in the CLI repository; see its
[usage and trust instructions](https://github.com/KubeOrch/cli/blob/main/docs/RELEASE-VERIFICATION.md).

The [JSON Schema](compatibility-manifest-v1.schema.json) describes the positive
document shape. OrchCLI additionally enforces duplicate-key/UTF-8/size/depth and
lexical integer rules, component/artifact version equality, exact image tag/digest
equality, unique local files, cryptographic signatures and local file hashes.
A general JSON Schema pass alone is insufficient release verification.

## Exact identities and declared scope

Every manifest has `schema_version: 1`, a `release_version`, all nine repository
pins, and one to eight catalog artifacts. Each repository pin contains the exact
case-sensitive `repository`, a full lowercase nonzero 40-hex Git `commit`, and a
component `version`. Supported repository identities are:

```text
KubeOrch/.github
KubeOrch/agent
KubeOrch/cli
KubeOrch/community
KubeOrch/core
KubeOrch/docs
KubeOrch/landing
KubeOrch/skill
KubeOrch/ui
```

Versions use bounded (64 characters) `vMAJOR.MINOR.PATCH` with optional SemVer
prerelease identifiers, no build metadata and no numeric leading zeroes.
`release_version` identifies the compatible set; individual components may have
different versions. Each artifact version must exactly equal its owning
repository's version. Duplicate or missing repositories and duplicate artifact
identities fail. Git pins describe authenticated claims; the offline verifier
does not query Git or establish which sources produced a binary.

The catalog deliberately matches existing distribution shapes:

| Artifact ID | Repository | Kind | Platform |
| --- | --- | --- | --- |
| `orchcli_darwin_amd64` | `KubeOrch/cli` | `file` | `darwin/amd64` |
| `orchcli_darwin_arm64` | `KubeOrch/cli` | `file` | `darwin/arm64` |
| `orchcli_linux_amd64` | `KubeOrch/cli` | `file` | `linux/amd64` |
| `orchcli_linux_arm64` | `KubeOrch/cli` | `file` | `linux/arm64` |
| `orchcli_windows_amd64.exe` | `KubeOrch/cli` | `file` | `windows/amd64` |
| `orchcli_windows_arm64.exe` | `KubeOrch/cli` | `file` | `windows/arm64` |
| `core_linux_amd64` | `KubeOrch/core` | `image` | `linux/amd64` |
| `ui_linux_amd64` | `KubeOrch/ui` | `image` | `linux/amd64` |

Files require `filename` equal to their artifact ID, positive integer `size`
(maximum 512 MiB), and nonzero lowercase SHA-256 `sha256`. Images require `sha256`
and `reference`, exactly
`ghcr.io/kubeorch/{core|ui}:COMPONENT_VERSION@sha256:DIGEST`, where the tag and
digest equal their separate fields. Mutable tags, other registries/repositories,
unsupported platform/kind combinations and unknown fields fail.

The manifest may declare an explicit artifact subset. The success result lists
only files actually checked and image references authenticated as metadata.
Omitted artifacts/platforms gain no support or verification claim. In particular,
six CLI build targets do not establish physical ARM64 testing, and the current
Core/UI catalog does not introduce ARM64 container images. Agent/Helm publication
and future catalog expansion require real artifacts and a future contract.

## Canonical signing bytes

Signature algorithm is Ed25519 (pure Ed25519, no prehash). No algorithm selector,
embedded signing key, certificate URL or automatic key discovery is accepted.
Trust comes exclusively from an independently authenticated public key explicitly
supplied to the verifier, encoded as one Ed25519 SPKI `PUBLIC KEY` PEM block.
Private signing keys use one unencrypted Ed25519 PKCS8 `PRIVATE KEY` PEM block.
Each key file is limited to 8 KiB; extra PEM blocks or prefix text fail.

Canonicalize the **validated complete manifest** as follows:

1. Sort repository pins by exact `repository` and artifacts by exact `id`, using
   ascending ASCII byte order.
2. Encode compact UTF-8 JSON without spaces or a trailing newline. Accepted
   strings contain ASCII catalog/version/hex characters and require no escapes.
   Integers use ordinary decimal notation with no fractional/exponent spelling.
3. Top-level field order is `schema_version`, `release_version`, `repositories`,
   `artifacts`. Repository field order is `repository`, `commit`, `version`.
   Artifact field order is `id`, `repository`, `version`, `kind`, `platform`,
   `sha256`, followed by `filename`, `size` for files or `reference` for images.
   Variant-inapplicable fields are absent.
4. Prefix those JSON bytes with the exact ASCII string
   `KubeOrch release manifest v1` followed by one LF (`0x0a`). There is no NUL.
   Sign all prefixed bytes. Formatting/key/identity order in the input document
   does not affect the signature; every accepted semantic field does.

The detached signature file is the standard padded base64 encoding of the raw
64-byte signature, optionally followed by one LF or CRLF, at most 128 bytes.
Embedded newlines, spaces, noncanonical base64, extra lines and raw binary
signatures fail. The verifier reports SHA-256 of the entire domain-prefixed
payload as `signed_payload_sha256`.

Manifest JSON is bounded to 64 KiB and depth 8. Duplicate keys (including escaped
aliases), unknown/missing/case-aliased keys, explicit nulls, trailing values,
invalid UTF-8 and unsupported schema versions fail before signature verification.
Local file contents are hashed only after signature validation. All declared
files require explicit local paths; extra/missing/duplicate mappings and the
same file reused through aliases or hardlinks fail. Symbolic links, special
files, UNC paths and URLs are unsupported. Verification performs no download,
installation, execution or write.

## Remaining release gates

Maintainers must establish and protect a real release trust root, review exact
component compatibility, build actual artifacts, verify build provenance and
platform acceptance, sign and publish the manifest/signature and artifacts, and
define key rotation/revocation and rollback policy. None of those steps is
automatically performed by this contract or its local fixtures. The CLI's
existing GitHub/npm/checksum pipeline and image defaults are unchanged.
