# Changelog — ir-schema

All notable changes to the IntentGraph JSON Schema package are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Schema versioning follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

The `graph_version` field inside a produced IntentGraph document reflects the
**IR schema version** used to produce that graph. It is distinct from the
`ir-schema` package version below, but they are expected to track together:
a breaking IR schema change requires a new `graph_version` value.

## Backwards-Compatibility Policy

- **Patch releases** (e.g. 1.0.0 → 1.0.1): documentation fixes, additional
  examples, or relaxed optional field constraints. All existing valid instances
  remain valid.
- **Minor releases** (e.g. 1.0.0 → 1.1.0): new optional fields or new allowed
  values in existing optional fields. All existing valid instances remain valid.
  Consumers that ignore unknown optional fields are unaffected.
- **Major releases** (e.g. 1.0.0 → 2.0.0): breaking changes — added required
  fields, removed fields, changed field types, or renamed fields. A new major
  version requires a corresponding ADR and must be paired with a bump in the
  `graph_version` field carried by produced graphs.

Producers MUST NOT claim a `graph_version` that is newer than the schema version
they were built against. Consumers MUST reject graphs with a `graph_version` they
do not recognize (fail-closed, per ADR-0008).

## [1.0.0] — (pending Tier 1 public release)

### Added

- `intent-graph.schema.json` — root IntentGraph document (JSON Schema Draft 2020-12).
- `provenance-record.schema.json` — standalone ProvenanceRecord shape.
- `tool-calendar-request.v1.schema.json` — tool-egress calendar request.
- `tool-reminder-request.v1.schema.json` — tool-egress reminder request.
- `examples/` — worked graph instances (schedule-followup, reminder-request,
  delegation-request, and additional family examples).
- `$id` values migrated to stable namespace `https://schemas.lexicor.dev/intent-graph/v1/`.

### Changed

- Schema published under Apache 2.0 (was internal only).

## [0.x.x] — Pre-release (internal)

Development history tracked in the monorepo `CHANGELOG.md` under the
`[Unreleased]` section.
