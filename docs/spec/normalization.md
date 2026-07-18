# IntentGraph normalization (reference)

This document defines deterministic normalization used by the reference implementation in `packages/lexicor`. Normalized graphs are suitable for stable hashing, codec input, and semantic equivalence baselines.

## Conventions

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT",
"RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as
described in BCP 14 [RFC 2119] [RFC 8174] when, and only when, they appear in all capitals, as
shown here.

## Rules

1. **Top-level keys** — All object keys are sorted lexicographically at every nesting depth (UTF-8 code point order).

2. **Entities** — Sorted by `id`. Within each entity: keys sorted; `aliases` sorted lexicographically; `attributes` keys sorted if present.

3. **Predicates** — Sorted by `id`. Within each frame: keys sorted; `modifiers` sorted by `id` of each semantic atom.

4. **Constraints** — `temporal` and `logical` arrays sorted by `(kind, target or "", value or "", lhs or "", rhs or "")`, then JSON-serialized member lists for logical `members` (sorted).

5. **Arrays of strings** — `context_refs`, `risk_flags`, `members` (inside logical constraints): sorted lexicographically.

6. **Omitted vs empty** — Optional empty arrays may be omitted in normalized form for stability; the reference implementation **retains** keys present in the schema's `constraint_set` if they were present in input, but sorts their contents. Empty optional top-level fields (`context_refs`) are omitted if empty after normalize.

7. **Idempotency** — `normalize(normalize(g)) == normalize(g)` for any valid graph dict.

8. **IDs** — The normalizer does not invent new `id` values; it only reorders and canonicalizes structure.

## Worked example

Consider a minimal graph fragment where keys and arrays are not yet in canonical order:

**Before normalization:**

```json
{
  "intent_type": "conditional_request",
  "id": "intent_244",
  "graph_version": "1.0.0",
  "entities": [
    {
      "canonical_name": "procurement",
      "id": "ent_procurement",
      "entity_type": "org_unit",
      "confidence": 0.93
    },
    {
      "id": "ent_draft",
      "entity_type": "document",
      "canonical_name": "draft",
      "confidence": 0.91
    }
  ],
  "predicates": [],
  "constraints": {
    "logical": [],
    "temporal": [],
    "risk_flags": [],
    "ambiguity": []
  }
}
```

**After normalization:**

```json
{
  "confidence": null,
  "constraints": {
    "ambiguity": [],
    "logical": [],
    "risk_flags": [],
    "temporal": []
  },
  "entities": [
    {
      "canonical_name": "draft",
      "confidence": 0.91,
      "entity_type": "document",
      "id": "ent_draft"
    },
    {
      "canonical_name": "procurement",
      "confidence": 0.93,
      "entity_type": "org_unit",
      "id": "ent_procurement"
    }
  ],
  "graph_version": "1.0.0",
  "id": "intent_244",
  "intent_type": "conditional_request",
  "predicates": []
}
```

Changes applied: top-level keys reordered alphabetically, entities sorted by `id` (`ent_draft` before `ent_procurement`), keys within each entity sorted, and constraint sub-objects sorted by key.

## Edge cases

- **Empty optional arrays** — `context_refs: []` is omitted from the normalized output. Constraint sub-arrays (`ambiguity`, `risk_flags`) are retained if they were present in the input, even when empty, because they belong to the `constraint_set` object.
- **Duplicate IDs** — The normalizer does **not** validate uniqueness of `id` fields; that is a schema validation concern. Duplicate IDs will be sorted but not deduplicated.
- **Missing optional fields** — Fields like `aliases`, `attributes`, `modifiers`, `provenance` are optional per the schema. The normalizer does not add them if absent; it only sorts them if present.
- **`members` in logical constraints** — The array is sorted lexicographically so that `["pred_a", "pred_b"]` and `["pred_b", "pred_a"]` normalize to the same form.

## Implementation and tests

The reference implementation is `lexicor.normalize.normalize_intent_graph`. The idempotency invariant (rule 7) is tested in `tests/unit/test_normalize.py`, alongside ordering checks on entities, predicates, and constraint arrays.

```python
from lexicor.normalize import normalize_intent_graph

normalized = normalize_intent_graph(graph_dict)
assert normalize_intent_graph(normalized) == normalized  # idempotency
```

## Relationship to equivalence

Normalization is a prerequisite for semantic equivalence: `lexicor.equivalence.compare_intent_graphs` expects both input graphs to be normalized (or normalizes them internally) before computing per-category fidelity scores.

The invariants that normalization preserves — stable key order, deterministic array sorting, idempotency — are the foundation for the round-trip guarantee described in [ADR-0006: Semantic equivalence validation](../adr/0006-semantic-equivalence-validation.md) and the IR [invariants section](ir.md#invariants).

## Canonical form (isomorphism-aware)

The standard normalizer preserves original entity and predicate IDs (rule 8). A separate module, `lexicor.canonical`, provides a stronger normalization that replaces IDs with deterministic hashes derived from structural content, making the output invariant under id relabeling.

### Two-level model

| Function | Module | ID behavior | Use case |
| --- | --- | --- | --- |
| `normalize_intent_graph(g)` | `lexicor.normalize` | Preserves original IDs | Codec input, equivalence baseline, round-trip |
| `canonicalize_graph(g)` | `lexicor.canonical` | Replaces IDs with `e_<hash>` / `p_<hash>` | Deduplication, content-addressed storage, structural equivalence |

Canonicalization calls `normalize_intent_graph` internally as its first step, then applies a 1-WL (Weisfeiler-Lehman) style iterative refinement:

1. Compute structural signatures for each entity (type, canonical name, aliases, attributes, confidence, provenance) and sort by signature.
2. Assign deterministic IDs: `e_<sha256[:16]>` for entities, `p_<sha256[:16]>` for predicates. Collisions are disambiguated with a counter suffix.
3. Remap predicate actor/object references and constraint targets to the new IDs.
4. Re-normalize the output.

### Functions

- **`canonicalize_graph(graph)`** — returns a normalized graph with structural IDs
- **`canonical_hash(graph)`** — SHA-256 of the canonical form, excluding the top-level `id` field. Content-addressed: identical structures hash identically regardless of naming.
- **`structurally_equivalent(a, b)`** — `True` if two graphs are identical under id relabeling

### Invariants

- `canonicalize_graph(canonicalize_graph(g)) == canonicalize_graph(g)` (idempotency)
- If `structurally_equivalent(a, b)` then `canonical_hash(a) == canonical_hash(b)`
- `canonical_hash` excludes the top-level `id` so that two graphs with different identity labels but the same structure produce the same hash

See [ADR-0023](../adr/0023-isomorphism-aware-canonical-form.md) for the design rationale.

## Security Considerations

Normalization is a deterministic, pure transformation: it sorts and re-orders fields in a JSON
object but does not evaluate, execute, or look up any field value. The following
security properties hold:

**No injection surface.** The normalizer does not interpret the semantic content of field values
(e.g., `canonical_name`, `predicate`, `constraint.kind`). Arbitrary string values in these fields
pass through unchanged. The normalization step itself introduces no injection risk; the risk from
malicious field values belongs to the producer-validation layer described in `ir.md`.

**Duplicate IDs.** Rule 8 states that the normalizer does not validate uniqueness of `id` fields.
Implementations MUST validate ID uniqueness as a separate step before or after normalization;
duplicate IDs can cause predictable-but-incorrect ordering behaviour in the codec.

**Idempotency as a correctness invariant.** The idempotency invariant (Rule 7) is a security
property as well as a correctness property: a normalizer that is not idempotent can produce
different digests for semantically identical content, undermining content-addressed storage and
equivalence checks. Implementations MUST test and enforce idempotency.

**Canonicalization for signing.** When a normalized graph is used as the input to a signing or
hashing operation, the implementation MUST apply `normalize_intent_graph` immediately before the
digest computation and MUST NOT allow any further modification between normalization and signing.
See RFC 8785 (JSON Canonicalization Scheme) for the complementary canonicalization used at the
transport layer.

## Privacy Considerations

The normalization algorithm is structure-preserving: it does not redact, pseudonymize, or
otherwise transform the semantic content of any field. If an input graph contains personal data
(see Privacy Considerations in `ir.md`), the normalized output contains the same personal data.
Deployers MUST apply data-handling policies before and after normalization, not rely on
normalization as a privacy control.

The `canonical_hash` function in `lexicor.canonical` produces a content-addressed digest of the
graph. This digest is structurally stable and reproducible: two graphs with the same semantic
content produce the same hash. In contexts where a hash value is itself identifiable (e.g., if
the underlying content is a person's name or intent), the hash MUST be treated with the same
sensitivity as the original data.

## IANA Considerations

This document has no IANA actions. Media type registration is handled by the IR specification
(`ir.md`) and the codec-packet specification (`codec-packet.md`).

## References

### Normative

- [RFC 2119] Bradner, S., "Key words for use in RFCs to Indicate Requirement Levels", BCP 14,
  RFC 2119, March 1997.
- [RFC 8174] Leiba, B., "Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words", BCP 14,
  RFC 8174, May 2017.
- [RFC 8785] Rundgren, A., Jordan, B., and S. Erdtman, "JSON Canonicalization Scheme (JCS)",
  RFC 8785, June 2020. (Referenced for transport-layer canonicalization context.)

### Informative

- [ADR-0006] "Mandatory semantic equivalence validation" — normalization and equivalence
  invariants.
- [ADR-0023] "Isomorphism-aware canonical form" — `canonicalize_graph` and `canonical_hash`
  design rationale.
- `ir.md` — IntentGraph IR specification (this repo).

## Open-domain ingress

The normalization pipeline accepts any syntactically valid IntentGraph dict as its input,
regardless of how the graph was produced.  [ADR-0052](../adr/0052-open-domain-ingress.md)
extended `lexicor.ingress` to produce valid graphs from text outside the 18 built-in directive
families through a four-tier dispatch cascade:

| Tier | Condition | Producer |
|------|-----------|---------|
| 1 | Text matches a built-in regex template | Sealed parser registry (ADR-0020) |
| 2 | Text matches a project-registered `FamilyTemplate` | `ProjectVocabulary.family_templates` (ADR-0052) |
| 3 | `lm_fallback=True` and an LM API key is configured | `lm_ingress.parse_with_lm` with `allow_intent_types` guard |
| 4 | `generic_fallback=True` and text passes shape gates | `parse_generic_directive` |

Tier 4 is intentionally permissive.  A graph produced by the generic-directive backstop passes
normalization without modification; all normalization rules (key sort, entity sort, constraint
sort, idempotency) apply identically.

### Shape gates for `parse_generic_directive`

`parse_generic_directive(text, max_len=4096)` applies the following gates in order.  All must
pass; the function returns `None` if any gate fails.

1. **Length**: `1 ≤ len(text.strip()) ≤ max_len`.
2. **Control characters**: characters in Unicode category `C` (except space, tab, newline) are
   stripped; the residual must not be entirely whitespace.
3. **Verb token**: at least one word from a closed verb set must appear in the token list
   (case-insensitive).  The verb set covers the most common directive verbs:
   `please`, `remind`, `schedule`, `delegate`, `notify`, `alert`, `inform`, `tell`,
   `escalate`, `cancel`, `status`, `review`, `acknowledge`, `reassign`, `update`, `book`,
   `arrange`, `extend`, `mark`, `flag`, `send`, `approve`, `request`, `complete`, `add`,
   `remove`, `do`, `run`, `check`, `get`, `set`, `create`, `delete`, `open`, `close`.
4. **Noun-like token**: at least one word of ≥ 2 characters that is not a stop word must remain
   after removing the first matched verb token.

When all gates pass, the function returns a minimal IntentGraph:

```json
{
  "id": "intent_generic",
  "intent_type": "generic_directive",
  "graph_version": "1.0.0",
  "confidence": 0.35,
  "entities": [{"id": "ent_subject", "entity_type": "task",
                "canonical_name": "<first noun-like token>", "confidence": 0.35}],
  "predicates": [{"id": "pred_action", "frame_type": "action",
                  "actor": "system", "predicate": "EXECUTE",
                  "object": "ent_subject", "certainty": "requested"}],
  "constraints": {"temporal": [], "logical": [], "risk_flags": [], "ambiguity": []},
  "provenance": {"source_message_id": "ingress_generic", "speaker": "user"}
}
```

The `confidence: 0.35` explicitly signals to downstream consumers (tool routing, equivalence
scoring) that this graph has structural uncertainty.  Callers SHOULD treat
`intent_type="generic_directive"` as a recoverable signal and prompt for clarification when the
application domain requires higher fidelity.

### `allow_intent_types` constraint (Tier 3)

When calling `parse_with_lm` through the ingress cascade with Tier 3, the allow-set is computed
as:

```
allow_intent_types = (
    set(lm_ingress._INTENT_TYPES)
    ∪ set(vocab.extra_intent_types)
    ∪ {t.intent_type for t in project_templates}
    ∪ {"generic_directive"}
)
```

The LM MUST produce an `intent_type` within this set.  Labels outside the set raise
`LMIngressError`, preventing label drift across dream cycles.

### Normalization is tier-agnostic

All four ingress tiers produce dicts that satisfy the IR JSON schema.  `normalize_intent_graph`
applies identically to output from any tier.  The only observable difference is `confidence`:
graphs from Tiers 1–2 typically carry `confidence ≥ 0.8`; LM graphs `0.7–0.9`; generic-directive
graphs `0.35`.

## Related

- [IR specification](ir.md)
- [ADR-0006: Semantic equivalence validation](../adr/0006-semantic-equivalence-validation.md)
- [ADR-0020: Ingress parser registry](../adr/0020-ingress-parser-registry.md)
- [ADR-0023: Isomorphism-aware canonical form](../adr/0023-isomorphism-aware-canonical-form.md)
- [ADR-0052: Open-domain NL ingress](../adr/0052-open-domain-ingress.md)
- [Repository guide](../development/repo-guide.md)
- [Getting started: Pipeline](../getting-started/pipeline.md)
