# Changelog — packet-schema

All notable changes to the TransportPacket JSON Schema package are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Schema versioning follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

The `packet_version` field inside a produced transport packet reflects the
**packet schema version** used to produce that envelope. It is distinct from the
`packet-schema` package version, but they are expected to track together.

## Backwards-Compatibility Policy

- **Patch releases**: documentation fixes or relaxed optional constraints.
  All existing valid packets remain valid.
- **Minor releases**: new optional envelope fields or new allowed enumeration
  values. All existing valid packets remain valid. Decoders that ignore unknown
  optional fields are unaffected.
- **Major releases**: breaking changes — added required fields, removed fields,
  changed field types, or renamed fields. Major bumps require an ADR, a new
  `packet_version` value, and updates to the symbol-table `supported_codec_names`.

Decoders MUST validate the `packet_version`, `ir_version`, `codec_name`, and
`symbol_table_version` fields against the loaded symbol table before decoding
(fail-closed, per ADR-0008). Receiving a packet with an unknown or incompatible
version set MUST produce an explicit error.

## [1.0.0] — (pending Tier 1 public release)

### Added

- `transport-packet.schema.json` — full envelope schema (JSON Schema Draft 2020-12).
- `$id` value migrated to stable namespace
  `https://schemas.lexicor.dev/transport-packet/v1/`.

### Changed

- Schema published under Apache 2.0 (was internal only).

## [0.x.x] — Pre-release (internal)

Development history tracked in the monorepo `CHANGELOG.md` under the
`[Unreleased]` section.
