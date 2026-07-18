# Codec and transport packet

## Conventions

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT",
"RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as
described in BCP 14 [RFC 2119] [RFC 8174] when, and only when, they appear in all capitals, as
shown here.

## Codec objectives

- Reduce transport size while preserving required semantics
- Support **deterministic decode** where the mode promises it
- Allow **multiple rendering strategies** and **version negotiation**

## Codec layers

1. **Canonical ordering** — Deterministic sort/normalization of graph structures  
2. **Symbol assignment** — Map ontology terms and structural markers to **internal symbol IDs**  
3. **Surface rendering** — Map symbol IDs to Han, ASCII mnemonics, indexed tuples, or other forms  

Internal symbol IDs are the **primary** compact layer; surface strings are derived (see ADR-002, ADR-003).

### Example internal symbols

- Logic: `SYM_IF`, `SYM_ALL`, `SYM_ANY`, `SYM_NOT`
- Actions: `SYM_APPROVE`, `SYM_CONFIRM`, `SYM_SCHEDULE`
- Roles: `SYM_VENDOR`, `SYM_LEGAL`, `SYM_PROCUREMENT`

## Rendering strategies

| Strategy | Use |
| --- | --- |
| Han controlled | Dense symbolic glyphs from a **bounded** lexicon (not natural Chinese prose) |
| ASCII compact | Debugging, ASCII-only environments |
| Indexed tuple | Machine-facing maximal compactness |
| Hybrid scaffold | Compact packet + short semantic gloss for the reasoning model |
| JSON / DSL | Tool and API consumption |

### Han controlled renderer (illustrative)

| Canonical | Han |
| --- | --- |
| IF | 若 |
| ALL_OF | 皆 |
| APPROVE | 批 |
| CONFIRM | 确 |
| SCHEDULE | 排 |
| VENDOR | 供 |
| LEGAL | 法 |
| PROCUREMENT | 采 |

Example codec string (controlled grammar, not natural language):

```text
若 皆[法 批 草][采 确 预] -> 排[供 次二]
```

## Transport packet

### Design goals

- Explicit typing, version safety, trust and fidelity metadata  
- Compatibility checks and optional model-selection hints  

### Required envelope fields

- `packet_version`
- `ir_version`
- `codec_name`
- `codec_version`
- `render_strategy`
- `symbol_table_version`
- `payload`
- `payload_mode`
- `fidelity_class`
- `trust`
- `checks`
- `provenance`

### Payload modes

- `semantic_transport`
- `semantic_transport_scaffolded`
- `compact_only`
- `execution_ready`
- `display_only`
- `debug_roundtrip`

### Fidelity classes

- `strict`
- `semantic_lossless`
- `semantic_compact`
- `semantic_lossy`
- `intent_only`

### Example envelope (illustrative)

```json
{
  "packet_version": "1.0.0",
  "ir_version": "1.0.0",
  "codec_name": "glyph-compact",
  "codec_version": "0.3.0",
  "render_strategy": "han_controlled",
  "symbol_table_version": "core-sym-12",
  "payload": "若 皆[法 批 草][采 确 预] -> 排[供 次二]",
  "payload_mode": "semantic_transport",
  "fidelity_class": "semantic_lossless",
  "trust": {
    "source_agent": "planner-agent",
    "signed": false,
    "policy_validated": true
  },
  "checks": {
    "checksum": "sha256:…",
    "roundtrip_verified": true
  },
  "provenance": {
    "source_message_id": "msg_12",
    "created_at": "2026-03-28T12:00:00Z"
  }
}
```

### End-to-end packet (reference implementation)

Using the actual `core-sym-1` table and `lexicor-line-v1` codec to encode the schedule-followup example:

**ASCII compact payload:**

```text
G intent_244 conditional_request 1.0.0
E ent_budget_ceiling budget_object budget_ceiling
E ent_draft document draft
E ent_legal org_unit legal
E ent_procurement org_unit procurement
E ent_vendor party vendor
P pred_legal_approve_draft action ent_legal APPROVE ent_draft asserted
P pred_procurement_confirm_budget action ent_procurement CONFIRM ent_budget_ceiling asserted
P pred_schedule_followup action system SCHEDULE_FOLLOWUP ent_vendor requested
T scheduled_for NEXT_TUESDAY pred_schedule_followup
L must_all_hold_before pred_schedule_followup pred_legal_approve_draft,pred_procurement_confirm_budget
```

**Envelope wrapping that payload:**

```json
{
  "packet_version": "1.0.0",
  "ir_version": "1.0.0",
  "codec_name": "lexicor-line-v1",
  "codec_version": "0.1.0",
  "render_strategy": "ascii_compact",
  "symbol_table_version": "core-sym-1",
  "payload": "G intent_244 conditional_request 1.0.0\nE ent_budget_ceiling ...",
  "payload_mode": "semantic_transport",
  "fidelity_class": "semantic_lossless",
  "trust": { "source_agent": "harness", "signed": false, "policy_validated": true },
  "checks": { "roundtrip_verified": true },
  "provenance": { "source_message_id": "msg_12" }
}
```

The `codec_name`, `codec_version`, and `symbol_table_version` match exactly what `core-sym-1.json` declares (`supported_codec_names: ["lexicor-line-v1"]`, `codec_version: "0.1.0"`).

### Indexed tuple strategy

The `indexed_tuple` strategy replaces string line markers with integer IDs and uses tab as the field separator for maximum compactness on machine-to-machine hops.

**Marker ID mapping:**

| Marker | ID |
| --- | ---: |
| graph (G) | 0 |
| version (V) | 1 |
| confidence (F) | 2 |
| output_pref (O) | 3 |
| provenance (R) | 4 |
| context (C) | 5 |
| entity (E) | 6 |
| entity_attr (EA) | 7 |
| pred (P) | 8 |
| temporal (T) | 9 |
| logical (L) | 10 |
| risk (W) | 11 |
| ambiguity (B) | 12 |
| pred_modifiers (PM) | 13 |
| pred_props (PP) | 14 |
| pred_provenance (PR) | 15 |
| entity_provenance (EP) | 16 |
| causal (CC) | 17 |
| dependency (CD) | 18 |

Markers 13--18 are **v2 codec** markers (symbol table `core-sym-2`). See ADR-0019.

**Example indexed_tuple payload** (schedule-followup, abbreviated):

```text
0	conditional_request	intent_244
1	1.0.0
6	ent_vendor	party	vendor	0.9	supplier
8	pred_schedule_followup	action	system	SCHEDULE_FOLLOWUP	ent_vendor	requested
9	scheduled_for	pred_schedule_followup	NEXT_TUESDAY
10	must_all_hold_before	pred_schedule_followup	pred_legal_approve_draft	pred_procurement_confirm_budget
```

**Producer / consumer:**

- `lexicor.codec.to_indexed_tuple_payload(ascii_lines, table)` converts ASCII marker lines to the indexed form.
- `lexicor.codec.from_indexed_tuple_payload(payload, table)` reverses the transformation.
- `lexicor.packet.build_packet(graph, render_strategy="indexed_tuple")` and `decode_packet_to_graph` handle indexed_tuple packets end-to-end.

## Version negotiation and fail-closed behavior

The decoder validates incoming packets against the loaded symbol table:

1. Check `symbol_table_version` matches the table's `symbol_table_version`.
2. Check `ir_version` is in the table's `supported_ir_versions` array.
3. Check `codec_name` is in the table's `supported_codec_names` array.

If any check fails and `reject_unknown_symbol_table` is `true`, the packet is **rejected** with an explicit error — no silent best-effort decode. This is the fail-closed guarantee from [ADR-0008](../adr/0008-unknown-symbol-tables-fail-closed.md).

### Troubleshooting version mismatches

To verify fail-closed behavior in your environment:

```bash
lexicor-roundtrip reject-probe packages/ir-schema/examples/schedule-followup.json
```

This command deliberately mutates version fields (e.g. sets `symbol_table_version` to an unknown value) and confirms that the decoder rejects the packet. Common error patterns:

- **Unknown symbol table** — `"Unknown or incompatible symbol_table_version"` when the table ID does not match.
- **Unsupported IR version** — Rejection when `ir_version` is not in `supported_ir_versions`.
- **Unsupported codec name** — Rejection when `codec_name` is not in `supported_codec_names`.

## Compression characteristics

The line codec introduces per-graph overhead: ~7 fixed lines (graph header, version, confidence, output preferences, provenance, and constraint sentinels) regardless of graph size. Compression becomes positive for graphs with roughly 2+ entities and 1+ predicates. Observed ratios on the reference examples:

| Graph size | Compression ratio | Token savings |
| --- | ---: | --- |
| 5 entities, 6 predicates | 0.62 | 38% |
| 3 entities, 3 predicates | 0.70 | 30% |
| 2 entities, 1 predicate | 0.83–0.91 | 9–17% |

For multi-hop handoffs, savings compound: hops 2+ carry only the compact payload while the NL-repeat baseline retransmits the full directive at every hop. Run `lexicor-roundtrip handoff-bench --hops 5` to measure on your own corpus.

The `compression_ratio` field in the harness trace reports the per-graph ratio. Values >= 1.0 indicate the graph is below the crossover point.

### Empty constraint sentinels (codec 0.2.0+)

When a constraint category key exists but the list is empty (e.g. `temporal: []`), the codec emits a sentinel line (`T .` or `L .`) to preserve the key through round-trip. See [ADR-0016](../adr/0016-codec-sentinel-empty-constraints.md).

## Packet signing (ADR-0018)

Transport packets support optional cryptographic signing for tamper evidence.

**Algorithms:**
- `hmac-sha256` -- HMAC-SHA256 (stdlib, core library)
- `ecdsa-p256` -- ECDSA P-256 (requires `cryptography`, API layer only)

**Signed fields:** `packet_version`, `ir_version`, `codec_name`, `codec_version`, `render_strategy`, `symbol_table_version`, `payload`, `payload_mode`, `fidelity_class`. The `trust` and `checks` objects are excluded from the digest.

**Canonicalization:** RFC 8785 (JSON Canonicalization Scheme / JCS) is used to produce a deterministic byte string from the signed fields before computing the HMAC or signature.

**Key rotation:** `trust.key_id` identifies the signing key. `verify_packet` accepts a `key_resolver` callable for multiple active keys during rotation.

**Unsigned packets:** `verify_packet` returns `True` when `trust.signed` is falsey — verification is opt-in. When `trust.signed` is truthy, a missing or empty `trust.signature` returns `False` (fail closed) so signature stripping cannot downgrade a signed packet.

## Temporal constraint extensions (codec 0.3.0+)

The `T` (temporal) marker line supports optional `lhs` and `rhs` fields for constraints that reference predicate endpoints (e.g. "X must complete before Y starts"):

```text
T <kind> <target|_> <value|_> [<lhs|_> <rhs|_>]
```

When `lhs` or `rhs` is absent, the sentinel `_` is emitted. The sentinel is also used for empty `target` and `value` fields across both temporal and logical constraint lines, replacing the previous behavior where an empty string was indistinguishable from a missing field. See [ADR-0016](../adr/0016-codec-sentinel-empty-constraints.md) for the sentinel pattern.

Example:

```text
T before _ _ pred_a pred_b
T deadline_by pred_schedule NEXT_TUESDAY
```

The first line expresses "pred_a before pred_b" with no target or value. The second is a standard temporal constraint with no lhs/rhs (fields omitted from the wire).

## Layered encoding (Matryoshka codec)

The `lexicor.layered_codec` module encodes an IntentGraph as four progressive fidelity layers. Each layer builds on the previous; a receiver can truncate at any layer boundary and still decode a valid lower-fidelity graph.

| Layer | Content | Minimum viable decode |
| ---: | --- | --- |
| 0 | Graph header, version, entity skeleton (ID, type, name) | Intent type + entity inventory |
| 1 | Predicate frames, graph confidence | Full action semantics |
| 2 | Constraints (temporal, logical, risk flags, causal, dependency) | Execution ordering |
| 3 | Rich fields (modifiers, provenance, attributes, ambiguity, polarity/tense/scope, output preferences, context refs) | Complete fidelity |

**Wire format:** Layers are separated by `---LAYER N---` boundary markers:

```text
---LAYER 0---
G conditional_request intent_244
V 1.0.0
E ent_vendor party vendor _
---LAYER 1---
F 0.9
P pred_schedule action system SCHEDULE_FOLLOWUP ent_vendor requested
---LAYER 2---
T scheduled_for pred_schedule NEXT_TUESDAY
---LAYER 3---
EA ent_vendor <base64-attrs>
R <base64-provenance>
```

**Functions:**
- `encode_layered(graph, table)` — produces 4 lists of marker lines
- `decode_layered(layers, table, max_layer=3)` — flattens layers up to `max_layer` and delegates to `decode_lines`
- `layered_payload(layers)` / `parse_layered_payload(payload)` — serialize/deserialize the boundary format

See [ADR-0025](../adr/0025-matryoshka-layered-codec.md) for the design rationale. The `fidelity_tier` field in negotiation contracts (ADR-0027) maps to the maximum layer a receiver processes.

## Delta encoding

For multi-turn conversations and streaming agents, the `lexicor.delta` module transmits only changes between successive IntentGraphs:

```
apply_delta(base, compute_delta(base, target)) == normalize_intent_graph(target)
```

The delta dict tracks eight change categories: `entities_added`, `entities_removed`, `entities_modified`, `predicates_added`, `predicates_removed`, `predicates_modified`, `constraints_changed`, and `metadata_changed`.

**Functions:**
- `compute_delta(base, target)` — normalizes both inputs, computes field-level diffs
- `apply_delta(base, delta)` — applies removals, modifications, then additions; returns normalized output
- `delta_payload(delta)` / `parse_delta_payload(payload)` — compact JSON serialization

See [ADR-0026](../adr/0026-graph-delta-encoding.md) for the design rationale. The `delta_mode` flag in negotiation contracts (ADR-0027) signals both parties support delta encoding.

## Agent fidelity negotiation

Before exchanging packets, agents can negotiate compatible parameters using a three-phase protocol (`lexicor.negotiation`):

1. **Advertise** — each agent declares supported codecs, symbol tables, fidelity tiers, and optional features (signing, delta, layered, encryption, compact-only)
2. **Negotiate** — selects highest-preference parameters both support; raises `NegotiationError` on incompatibility
3. **Bind** — serializes the agreed `SessionContract` for inclusion in packet metadata

The negotiation is deterministic, fail-closed, and extensible. See [ADR-0027](../adr/0027-fidelity-negotiation-protocol.md).

The in-process protocol does not define a wire format. [ADR-0028](../adr/0028-on-wire-negotiation-handshake.md) specifies an on-wire handshake with `ADVERTISE`, `OFFER`, and `CONFIRM`/`REJECT` message types, session binding via `session_id`, and a `session` block extension to the transport-packet envelope for carrying fidelity tier, payload kind (`full_graph` | `delta`), and delta sequencing metadata.

### Session state machine

The on-wire handshake follows a three-step state machine managed by an externalized `SessionStore` (in-memory with TTL, or Redis for production):

1. `ADVERTISE` — agent publishes capabilities; stored in the session store keyed by agent ID
2. `OFFER` — initiating agent proposes a session contract; session created in `pending` state
3. `CONFIRM` — receiving agent accepts; session transitions to `active`
4. `REJECT` — receiving agent declines; session deleted

Only `active` sessions are valid for packet build and decode. `build_packet` and `decode_packet_to_graph` enforce this via the session store — packets referencing a non-active session are rejected (fail-closed). Sessions expire after the configured TTL (default 3600s).

API endpoints: `POST /v1/negotiate/advertise`, `POST /v1/negotiate/offer`, `POST /v1/negotiate/confirm`, `POST /v1/negotiate/reject`.

### Federated agent trust

Agents in federated meshes carry verifiable identity via `AgentToken` — a JWT-like token (HMAC-SHA256, stdlib-only) with claims `sub` (agent ID), `aud` (target API), `iat`, `exp`. The `trust.source_agent` field in the packet envelope is validated against the authenticated token subject. See [ADR-0029](../adr/0029-federated-agent-trust.md).

### Relay forwarding

The `RelayAgent` (`lexicor.relay`) enables multi-hop packet forwarding between two sessions (upstream/downstream). On each forward, the relay decodes from the upstream session, optionally re-encodes with a different fidelity tier or render strategy for the downstream session, and maintains delta sequence continuity.

## Encrypted payloads

Payload encryption provides confidentiality on top of the existing integrity (signing) mechanism. Encryption is negotiated per-session and uses AES-256-GCM with HKDF-derived session keys.

### Negotiation

- `supports_encryption` flag on `AgentCapabilities` during ADVERTISE
- `prefer_encryption` flag on `OfferRequest` during OFFER
- When both parties support encryption, the session contract records `encryption_required: True` and `encryption_algorithm: "aes-256-gcm"`

### Key derivation

Session keys are derived deterministically from a shared secret and the session ID:

```
key = HKDF-SHA256(secret, salt=session_id, info="lexicor-session-key", length=32)
```

Keys are never transmitted in the packet envelope. Both parties derive independently from the shared secret established out-of-band.

### Wire format

When encryption is active, the `payload` field carries base64-encoded ciphertext instead of plaintext codec output. The `trust` block gains an `encryption` sub-object:

```json
{
  "trust": {
    "source_agent": "planner-agent",
    "signed": true,
    "encryption": {
      "encrypted": true,
      "algorithm": "aes-256-gcm",
      "kid": "session-key-1",
      "iv": "<base64>",
      "tag": "<base64>"
    }
  }
}
```

Signing operates on the plaintext payload before encryption; verification decrypts first.

### Dependency

Encryption requires the `cryptography` library, available via `pip install lexicor[crypto]`. The stdlib HKDF key derivation works without the extra.

See [ADR-0030](../adr/0030-encrypted-payloads.md).

## Domain extension tables

Domain-specific symbol tables extend the base `core-sym-*` tables for vertical deployments. Extension tables are content-addressed and validated at registration time.

### Policy

1. Extensions must be **supersets** of the declared base table — all base symbols preserved
2. Tables are **content-addressed** via SHA-256 hash of their canonical JSON
3. The `table_registry` (`lexicor.table_registry`) stores registered extensions in memory
4. `resolve_symbol_table()` resolves by name or content hash, falling back to the registry
5. Unknown tables trigger fail-closed rejection at decode time

### API

- `POST /v1/tables/register` — register an extension table (validates superset, computes content hash)
- `GET /v1/tables/{table_id}` — resolve a registered table by content hash

### Ontology alignment

`lexicor.ontology.validate_graph_vocabulary()` accepts an optional `extension` vocabulary dict. `merge_extension_vocabulary()` combines the base `core-v1` vocabulary with domain-specific additions for validation.

See [ADR-0031](../adr/0031-domain-extension-policy.md).

## Direct compact mode

An operating mode where the LM reasons directly on compact payload symbols without English scaffolding.

### Payload mode

`compact_only` — new enum value in `payload_mode`. Semantics: the payload is the sole information carrier. `build_packet` refuses to attach `scaffold_gloss` when this mode is active.

### Prompt builder

`compact_prompt(payload, table, tier=None)` in `lm_adapter.py` builds a two-message chat array:

- **System:** symbol table legend (marker meanings, entity types, predicates)
- **User:** the full compact payload (optionally tier-truncated for layered payloads)

### Per-tier evaluation

```bash
lexicor-roundtrip gold-eval --mode compact
```

Encodes each gold corpus graph, truncates to each tier (0-3), decodes, and scores equivalence to quantify degradation at lower fidelity tiers.

### Swarm benchmark

`CompactLexicorAgent` runs as a third lane alongside `NLAgent` and `LexicorAgent`, using `compact_prompt()` and emitting `compact_only` packets.

See [ADR-0034](../adr/0034-direct-compact-mode.md).

## Dynamic encoding selection

Candidate encodings SHOULD be evaluated with a **model-aware** token cost estimator: plain structured English, ASCII mnemonic, Han packet, tuple form, compact JSON. Choose the minimal-cost candidate that meets fidelity and risk thresholds (ADR-010).

## Security Considerations

**Payload injection.** The `payload` field carries a codec-encoded representation of an
IntentGraph. Malicious producers can embed arbitrary byte sequences. Decoders MUST validate the
decoded output against the IntentGraph JSON Schema before any further processing. Decoders MUST
NOT pass raw payload bytes to a language model as trusted instructions.

**Symbol table integrity.** Symbol table content (marker IDs, predicate mappings) directly
controls how line markers are interpreted during decode. An attacker who can substitute a symbol
table can cause arbitrary field remapping. Implementations MUST authenticate the symbol table
source and verify its content hash (`SHA-256` of the canonical JSON form) before use. The
fail-closed mechanism (ADR-0008) ensures that a decode attempt with an unrecognized
`symbol_table_version` MUST raise an explicit error rather than silently applying a best-effort
fallback.

**Version-field forgery.** The `packet_version`, `ir_version`, `codec_version`, and
`symbol_table_version` fields are plain strings. A forged or mutated packet can claim a version
the receiver does not support. The fail-closed validation (Section "Version negotiation and
fail-closed behavior") MUST be applied before any decode. Receivers MUST reject packets where
the declared version set does not match the loaded symbol table's `supported_ir_versions` and
`supported_codec_names` arrays.

**Packet signing.** The optional signing mechanism (ADR-0018) uses HMAC-SHA256 over an RFC 8785
(JCS) canonical form of the signed fields. Signed packets provide tamper evidence for the packet
envelope and payload. Implementations MUST use constant-time comparison when verifying HMAC tags
to prevent timing side-channels. The `trust.signed` field being `false` MUST NOT be interpreted
as "verified unsigned"; it means signing was not applied and the receiver MUST make an explicit
policy decision about whether to accept unsigned packets.

**Encrypted payloads.** When `trust.encryption.encrypted` is `true`, the `payload` field contains
AES-256-GCM ciphertext. The GCM authentication tag MUST be verified before the plaintext is used.
Decryption failure MUST result in packet rejection. The HKDF-derived session key MUST NOT appear
in logs, traces, or error messages.

**Compressed or layered payloads.** Layered encoding (`---LAYER N---` boundary markers) and
delta encoding expand the attack surface for malformed input. Parsers MUST impose a maximum layer
count and a maximum payload length. `parse_layered_payload` and `parse_delta_payload` MUST
reject inputs that exceed implementation-defined bounds.

**Federated relay.** When a relay agent re-encodes a packet for a downstream session, it MUST
recompute all version and checksum fields. Forwarding a packet without re-validation is
equivalent to trusting an upstream without verification, which violates the fail-closed guarantee.

## Privacy Considerations

**Payload content.** The `payload` field encodes an IntentGraph, which may contain personal
names, organizational names, or behavioral intent sequences (see Privacy Considerations in
`ir.md`). Transport-layer confidentiality (TLS) protects the packet in transit; deployers MUST
apply appropriate at-rest encryption and access controls for stored packets.

**Provenance fields.** The `provenance.source_message_id` and `provenance.created_at` fields can
link a packet to a specific user interaction or session. These fields SHOULD be omitted or
pseudonymized when packets are stored for audit or debugging purposes in multi-user deployments,
unless the deployer has a lawful basis for retaining the linking data.

**`trust.source_agent` identity.** The `source_agent` field identifies the originating agent.
In deployments where agent identity maps to a natural person (e.g., a named assistant profile),
this field constitutes personal data. Implementations MUST treat it accordingly.

**Checksum and hashes.** The `checks.checksum` field is a SHA-256 digest of the payload. Payload
digests are not PII, but in contexts where the digest is stable and the payload is small or
predictable, the digest may be used to confirm the presence of known content. Deployers SHOULD be
aware of this risk in content-addressed storage scenarios.

## IANA Considerations

This specification requests IANA registration of the following media types:

**application/lexicor-packet**
- Type name: application
- Subtype name: lexicor-packet
- Required parameters: none
- Optional parameters: `version` (semver string matching `packet_version`)
- Encoding considerations: UTF-8 encoded JSON.
- Security considerations: See Security Considerations in this document.
- Interoperability considerations: Consumers MUST validate the document against the TransportPacket
  JSON Schema (JSON Schema Draft 2020-12) available at the namespace URL recorded in `$id` before
  decoding the `payload` field.
- Published specification: This document.
- Applications: Multi-agent message transport, semantic mediation gateways.
- Contact: See Author's Address in the IETF Internet-Draft form of this specification.
- Intended usage: COMMON

**application/intent-graph-symbols+json**
- Type name: application
- Subtype name: intent-graph-symbols+json
- Required parameters: none
- Optional parameters: `version` (string matching `symbol_table_version`)
- Encoding considerations: UTF-8 encoded JSON.
- Security considerations: Symbol tables directly control decode behaviour; see Security
  Considerations in this document.
- Published specification: This document.
- Applications: Symbol table distribution for Lexicor codec implementations.
- Contact: See Author's Address in the IETF Internet-Draft form of this specification.
- Intended usage: COMMON

This specification also requests that IANA create a registry named "IntentGraph Codec Names" with
the following initial entry:

| Codec Name          | Reference           |
|---------------------|---------------------|
| lexicor-line-v1    | This document       |
| lexicor-line-v2    | This document       |

New entries require a Specification Required designation per RFC 8126.

## References

### Normative

- [RFC 2119] Bradner, S., "Key words for use in RFCs to Indicate Requirement Levels", BCP 14,
  RFC 2119, March 1997.
- [RFC 8174] Leiba, B., "Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words", BCP 14,
  RFC 8174, May 2017.
- [RFC 8785] Rundgren, A., Jordan, B., and S. Erdtman, "JSON Canonicalization Scheme (JCS)",
  RFC 8785, June 2020. (Used for signed-field canonicalization in packet signing.)
- [RFC 8126] Cotton, M., Leiba, B., and T. Narten, "Guidelines for Writing an IANA
  Considerations Section in RFCs", BCP 26, RFC 8126, June 2017.
- JSON Schema Draft 2020-12. (Governs the TransportPacket schema.)
- `ir.md` — IntentGraph IR specification (this repo). (Normative: packet payloads MUST conform
  to a valid IntentGraph document.)

### Informative

- [ADR-0007] "Typed, versioned packet envelopes"
- [ADR-0008] "Unknown symbol tables fail closed"
- [ADR-0018] "Mandatory packet signing" — HMAC-SHA256 and ECDSA P-256 signing algorithms.
- [ADR-0025] "Variable-granularity layered codec (Matryoshka encoding)"
- [ADR-0026] "Graph delta encoding"
- [ADR-0027] "Agent fidelity negotiation protocol"
- [ADR-0028] "On-wire negotiation handshake"
- [ADR-0029] "Federated agent trust model"
- [ADR-0030] "Encrypted payloads"
- `normalization.md` — deterministic normalization (this repo).

## Related

- [IR specification](ir.md)
- [Tool egress: calendar request v1](tool-egress.md) (MVP stub JSON for calendar/workflow adapters)
- [Analysis and information theory](analysis.md) — MDL, entropy, SMATCH, algebra
- [Normalization](normalization.md) — canonical form
- [Security / trust model](../security/trust-model.md)
- [ADR-007](../adr/0007-packet-envelopes-typed-versioned.md), [ADR-008](../adr/0008-unknown-symbol-tables-fail-closed.md)
- [ADR-0025](../adr/0025-matryoshka-layered-codec.md), [ADR-0026](../adr/0026-graph-delta-encoding.md), [ADR-0027](../adr/0027-fidelity-negotiation-protocol.md)
- [ADR-0029](../adr/0029-federated-agent-trust.md), [ADR-0030](../adr/0030-encrypted-payloads.md), [ADR-0031](../adr/0031-domain-extension-policy.md), [ADR-0034](../adr/0034-direct-compact-mode.md)
- [Getting started: Codec & symbols](../getting-started/codec-symbols.md)
- [Getting started: Trust & versions](../getting-started/trust-versions.md)
