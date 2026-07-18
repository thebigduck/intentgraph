# Changelog — symbol-tables

All notable changes to the symbol-table data package are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Symbol-table versioning follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Backwards-Compatibility Policy

Symbol tables are **versioned, fail-closed artifacts**. The following rules apply
(see also ADR-0008):

- **A symbol table, once published, is immutable.** Its `symbol_table_version`
  string is a permanent identifier. Existing instances that reference it MUST
  continue to decode correctly against that table indefinitely.
- **New tables** are introduced with a new version string (e.g. `core-sym-2`,
  `core-sym-3`). They are **supersets** of the previous table: all symbols
  present in version N MUST be present in version N+1 with the same IDs and
  meanings. New symbols may be added; existing symbols MUST NOT be renamed,
  renumbered, or removed.
- **Extension tables** (domain-specific) MUST declare the base table they extend
  in their `extends` field. They are content-addressed via their SHA-256 hash.
- **Decoders MUST reject** packets referencing an unknown
  `symbol_table_version`; best-effort fallback is prohibited.

The package version of `symbol-tables` (semver) reflects the most recent table
added to the `data/` directory. Adding a new table is a minor bump; no major bump
is expected because existing tables are immutable.

## [1.0.0] — (pending Tier 1 public release)

### Added

- `core-sym-1.json` — MVP symbol table (ASCII compact and Han controlled rendering).
- `core-sym-2.json` — v2 codec symbols (predicate modifiers, predicate properties,
  predicate provenance, entity provenance, causal and dependency markers).
- Symbol table format specification documented in `README.md`.

### Changed

- Package published under Apache 2.0 (was internal only).
- Note: `core-sym-3` (optimized compression table) is a Tier 3 commercial asset
  and is NOT included in this Tier 1 release.

## [0.x.x] — Pre-release (internal)

Development history tracked in the monorepo `CHANGELOG.md` under the
`[Unreleased]` section.
