# Canonical semantic IR

## Conventions

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT",
"RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as
described in BCP 14 [RFC 2119] [RFC 8174] when, and only when, they appear in all capitals, as
shown here.

## Goals

The IR must be:

- **Language-neutral** and **versionable**
- **Partially or fully reversible** depending on fidelity mode
- Compact enough for downstream encoding yet rich enough for constraints and provenance
- Stable enough for **deterministic equivalence checks**

Machine-readable schemas live in [`packages/ir-schema`](../../packages/ir-schema/README.md). The root document for the graph is [`intent-graph.schema.json`](../../packages/ir-schema/schema/intent-graph.schema.json) (JSON Schema Draft 2020-12).

## Object model

The minimum graph model includes:

| Type | Role |
| --- | --- |
| `EntityRef` | Normalized person, object, system, place, document, concept, or role |
| `SemanticAtom` | Smallest stable semantic unit (typed, namespaced) |
| `PredicateFrame` | Action, relation, assertion, requirement, or state transition |
| `ConstraintSet` | Temporal, logical, causal, dependency, ambiguity, risk |
| `IntentGraph` | Top-level package tying entities, predicates, constraints, context |
| `ProvenanceRecord` | Source spans, message IDs, pipeline stage (as needed) |
| `OutputPreference` | Target language, schema, fidelity hints |

## Schema `$defs` reference

Each `$defs` key in `intent-graph.schema.json` maps to a section below:

| `$defs` key | Section | Required fields |
| --- | --- | --- |
| `entity_ref` | EntityRef | `id`, `entity_type`, `canonical_name` |
| `predicate_frame` | PredicateFrame | `id`, `frame_type`, `predicate` |
| `constraint_set` | ConstraintSet | _(none — all arrays are optional)_ |
| `temporal_constraint` | Constraint kinds | `kind` |
| `logical_constraint` | Constraint kinds | `kind` |
| `ambiguity_marker` | Constraint kinds | `kind` |
| `semantic_atom` | SemanticAtom | `id`, `type`, `namespace`, `canonical_value` |
| `provenance_record` | ProvenanceRecord | _(none — all fields optional)_ |
| `output_preferences` | OutputPreference | _(none — `additionalProperties: true`)_ |

### EntityRef

Required: `id` (non-empty string), `entity_type`, `canonical_name`.

Optional: `aliases` (array of strings — alternative names, sorted during normalization), `attributes` (free-form object with `additionalProperties: true` — used for role annotations like `{ "role": "approver" }`), `confidence` (number 0–1), `provenance` (embedded `provenance_record`).

Examples: `ent_vendor` (party with alias `"supplier"`), `ent_legal` (org_unit with `attributes.role`). See [`schedule-followup.json`](../../packages/ir-schema/examples/schedule-followup.json) entities.

### PredicateFrame

Required: `id` (non-empty string), `frame_type` (e.g. `"action"`), `predicate` (canonical verb like `"APPROVE"`, `"CANCEL"`, `"CONFIRM"`, `"DELEGATE"`, `"ESCALATE"`, `"NOTIFY"`, `"REMIND"`, `"REQUEST_APPROVAL"`, `"SCHEDULE_FOLLOWUP"`).

Optional: `actor` (entity or system ID), `object` (entity ID), `modifiers` (array of `semantic_atom` — sorted by `id` during normalization), `polarity` (affirmative/negated), `certainty` (`"asserted"`, `"requested"`, etc.), `tense`, `scope`, `provenance`.

The `polarity`, `tense`, and `scope` fields are string-typed with no enumeration constraint in the MVP schema — they are extension points for richer modality.

Examples: all three predicates in `schedule-followup.json`, the `REMIND` predicate in [`reminder-request.json`](../../packages/ir-schema/examples/reminder-request.json).

### SemanticAtom

Required: `id`, `type`, `namespace`, `canonical_value`. Used inside `predicate_frame.modifiers` to attach fine-grained semantic annotations.

Optional: `label`, `confidence`, `provenance` (array of strings). Not exercised by current MVP examples but present in the schema for extension.

### ProvenanceRecord

Standalone shape: [`provenance-record.schema.json`](../../packages/ir-schema/schema/provenance-record.schema.json). Allowed keys today: `source_message_id`, `speaker`, `pipeline_stage`, `observed_at` (RFC 3339 date-time string). The same definition is embedded under `intent-graph.schema.json` `$defs.provenance_record` for root graph, entity, and predicate attachment.

### ConstraintSet

Contains typed arrays: `temporal`, `logical`, `causal`, `dependency`, `ambiguity`, `risk_flags`, and an optional `fidelity_requirements` string.

`causal` and `dependency` are extension arrays for graph relationship metadata. The machine-readable schema defines the current implementation shape.

### Constraint kinds (enumerations)

`temporal_constraint.kind` includes the core timing kinds `deadline_by`, `not_before`, `recurrence`, and `scheduled_for`. `logical_constraint.kind` includes `any_one_holds_before` and `must_all_hold_before`. The machine-readable schema may include additional implementation kinds used by examples or gold data.

`ambiguity` entries use `ambiguity_marker`: required `kind`, optional `detail` and `target`.

### OutputPreference

`target_schema` (e.g. `"calendar.request"`, `"task.reminder"`), `target_language`, `fidelity_mode` (enum: `strict`, `semantic_lossless`, `semantic_compact`, `semantic_lossy`, `intent_only`). `additionalProperties: true` allows extension.

### IntentGraph (top-level)

Required: `id`, `intent_type`, `entities`, `predicates`, `constraints`, `graph_version`.

Optional: `context_refs` (array of strings), `output_preferences`, `provenance`, `confidence` (number 0–1).

`graph_version` follows semver (`^\d+\.\d+\.\d+$`). This field identifies the **IR schema version** used to produce the graph. The `ir_version` field in the transport packet envelope references the same value, allowing the decoder to verify compatibility.

## Ontology and namespaces

Stable namespaces (examples):

- `core.entity.*`, `core.action.*`, `core.relation.*`, `core.constraint.*`
- `core.logic.*`, `core.time.*`, `core.modality.*`, `core.output.*`
- `domain.<vertical>.*` for extension packs

Example canonical symbols: `REQUEST`, `INFORM`, `SCHEDULE`, `APPROVE`, `CONFIRM`, `ALL_OF`, `ANY_OF`, `IF`, `NOT`, `BEFORE`, `AFTER`, `REQUIRED`, `OPTIONAL`, `UNCERTAIN`, `INFERRED`, `TARGET_LANGUAGE`, `TARGET_SCHEMA`.

Bootstrap lists for the current MVP examples and gold corpus (entity types, intent types, predicates, constraint kinds) live in [`packages/ontology-core/vocabulary/core-v1.json`](../../packages/ontology-core/vocabulary/core-v1.json).

## Examples

Source: "Schedule a follow-up with the vendor next Tuesday, only if legal approved the draft and procurement confirmed the budget ceiling."

The graph captures conditional scheduling, entities (vendor, legal, procurement, draft, budget), predicates (approve, confirm, schedule), and temporal/precondition constraints. See [`packages/ir-schema/examples/`](../../packages/ir-schema/examples/) for JSON aligned to the schema.

A second shape, **team reminder** ("Remind the team on Friday to submit the quarterly report."), uses `intent_type` `reminder_request`, predicate `REMIND`, and a `deadline_by` temporal constraint; see [`reminder-request.json`](../../packages/ir-schema/examples/reminder-request.json).

A third shape, **delegation request** ("Delegate the vendor onboarding review to procurement, escalating to the CFO if not completed by end of week."), uses `intent_type` `delegation_request`, predicates `DELEGATE` and `ESCALATE`, with `deadline_by` temporal and `any_one_holds_before` logical constraints; see [`delegation-request.json`](../../packages/ir-schema/examples/delegation-request.json).

For a walked-through reading of examples, see [Getting started: IntentGraph](../getting-started/intent-graph.md).

## Normalization

Deterministic normalization for stable equality and codec input is specified in [normalization.md](normalization.md) and implemented as `lexicor.normalize_intent_graph`.

## Invariants

- Every `IntentGraph` SHOULD reference a declared `graph_version` compatible with consumer tooling.
- Edges (`actor`, `object`, constraint endpoints) MUST reference defined entity or predicate IDs within the same graph document unless using a shared registry contract.
- Downstream codecs MUST NOT redefine ontology meaning; they only serialize the graph.
- Producers MUST NOT embed executable code or instructions in field values. All IR field values are data, not instructions.
- Consumers MUST treat all incoming IR as untrusted input until policy validation is complete.

## Security Considerations

IntentGraph documents are data structures, not execution instructions. However, implementers
MUST attend to the following:

**Injection via field values.** Entity names, predicate identifiers, and semantic atom values are
free-form strings. A malicious producer can embed prompts or instructions in these fields,
attempting to influence a consuming language model or downstream renderer. Consumers MUST NOT pass
raw IR field values to a language model as trusted instructions; they MUST treat all incoming
graphs as untrusted input and apply a policy validation step before rendering or executing.

**Unconstrained string lengths.** The IR schema does not bound the byte length of string fields
such as `canonical_name`, `aliases`, or `canonical_value`. Implementations SHOULD impose
application-level limits to prevent denial-of-service through excessively large documents.

**ID uniqueness.** The schema does not enforce uniqueness of `id` values within a document.
Implementations MUST validate that `id` values are unique within a graph before processing, as
duplicate IDs may cause unpredictable behaviour in graph traversal, normalization, and
equivalence checks.

**Graph_version mismatch.** Receiving an `IntentGraph` with a `graph_version` not supported by
the consumer codec or symbol table MUST NOT result in a silent best-effort decode. Implementations
SHOULD reject or quarantine such documents and report the incompatibility explicitly.

**Provenance spoofing.** The `provenance_record` fields (`source_message_id`, `speaker`,
`pipeline_stage`) are informational and carry no cryptographic binding to the claimed source.
Consumers MUST NOT grant elevated trust to a graph based solely on these fields. Cryptographic
attestation, if required, belongs at the transport layer (see the transport packet signing
mechanism in `codec-packet.md`).

**Confidential data in graphs.** IR graphs can express any semantic content, including personally
identifiable information (PII), credentials, or proprietary business data in `attributes` or
`canonical_name` fields. Deployers MUST classify what data may appear in graphs and apply
appropriate retention, redaction, and access-control policies. The Lexicor reference
implementation does not log full graph content in production mode.

## Privacy Considerations

IntentGraph does not define an identity system or a persistent subject identifier. However, the
following privacy considerations apply:

**Entity names as PII.** The `canonical_name` and `aliases` fields of `EntityRef` may carry
personal names, organizational names, or other identifying data. Deployers MUST treat these as
personal data under applicable privacy regulations (e.g., GDPR Article 4, CCPA) where applicable
and apply appropriate handling policies.

**Provenance fields.** The `observed_at` timestamp and `source_message_id` fields in a
`provenance_record` can link a graph to a specific interaction, individual, or session.
Implementations MUST NOT emit these fields in contexts where the linking of graph content to an
individual would constitute unauthorized processing of personal data.

**Aggregation risk.** Individual IntentGraph instances may appear innocuous, but a sequence of
graphs over time can reveal behavioral patterns, preferences, or intent sequences attributable to
an individual. Deployers operating in multi-user contexts MUST consider aggregation risk and
apply appropriate session isolation.

## IANA Considerations

This specification requests IANA registration of the following media type:

**application/intent-graph+json**
- Type name: application
- Subtype name: intent-graph+json
- Required parameters: none
- Optional parameters: `version` (semver string matching `graph_version`)
- Encoding considerations: The payload is UTF-8 encoded JSON. Binary encoding is not defined.
- Security considerations: See Security Considerations in this document.
- Interoperability considerations: Consumers MUST validate the document against the IntentGraph
  JSON Schema (JSON Schema Draft 2020-12) available at the namespace URL recorded in `$id`.
- Published specification: This document.
- Applications that use this media type: Multi-agent systems, semantic mediation layers, AI
  orchestration frameworks.
- Fragment identifier considerations: None.
- Additional information: none
- Contact: See Author's Address in the IETF Internet-Draft form of this specification.
- Intended usage: COMMON

## References

### Normative

- [RFC 2119] Bradner, S., "Key words for use in RFCs to Indicate Requirement Levels", BCP 14,
  RFC 2119, March 1997.
- [RFC 8174] Leiba, B., "Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words", BCP 14,
  RFC 8174, May 2017.
- [RFC 3339] Klyne, G. and C. Newman, "Date and Time on the Internet: Timestamps", RFC 3339,
  July 2002. (Used for `observed_at` field format.)
- JSON Schema Draft 2020-12. Wright, A., Andrews, H., Hutton, B., and G. Dennis, "JSON Schema:
  A Media Type for Describing JSON Documents", IETF Internet-Draft.

### Informative

- [ADR-0001] "Canonical semantic IR is authoritative" — design rationale for the IR-first
  architecture.
- [ADR-0006] "Mandatory semantic equivalence validation" — normalization and equivalence
  invariants.
- [ADR-0023] "Isomorphism-aware canonical form" — canonical hashing algorithm.
- `codec-packet.md` — line codec and transport packet specification (this repo).
- `normalization.md` — deterministic normalization algorithm (this repo).

## Related

- [Codec & packet specification](codec-packet.md)
- [Evaluation plan](../eval/plan.md)
- [Getting started: IntentGraph](../getting-started/intent-graph.md)
