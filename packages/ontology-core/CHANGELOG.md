# Changelog — ontology-core

All notable changes to the IntentGraph bootstrap ontology package are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Ontology versioning follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Backwards-Compatibility Policy

- **Patch releases**: documentation or label corrections that do not alter
  `ontology_id`, entity types, intent types, predicate names, or constraint kinds.
  All existing valid graphs remain valid.
- **Minor releases**: new entity types, intent types, predicates, or constraint
  kinds. All existing valid graphs remain valid; existing tooling that does not
  recognize new vocabulary terms SHOULD treat unknown terms as extension points
  and not reject the graph on that basis alone.
- **Major releases**: removal or rename of an existing term, change to the
  `ontology_id` value, or structural change to the vocabulary format. Major bumps
  require a new `ontology_id` value and an ADR documenting the migration path.
  Producers and consumers MUST validate against the declared `ontology_id`.

The `core-v1.json` and `core-v2.json` vocabularies are independently versioned
via their `ontology_id` field. Once published, a vocabulary file is immutable;
improvements are released as new files (e.g. `core-v3.json`).

## [1.0.0] — (pending Tier 1 public release)

### Added

- `core-v1.json` — Bootstrap vocabulary: entity types, intent types, predicates,
  constraint kinds for the initial MVP directive families.
- `core-v2.json` — Extended vocabulary: additional domains superseding `core-v1`
  for new multi-vertical instances.
- Vocabulary format documented in `README.md`.

### Changed

- Package published under Apache 2.0 (was internal only).

## [0.x.x] — Pre-release (internal)

Development history tracked in the monorepo `CHANGELOG.md` under the
`[Unreleased]` section.
