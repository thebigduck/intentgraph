# `packet-schema`

JSON Schema for the **transport packet envelope** ([codec-packet spec](../../docs/spec/codec-packet.md)).

## Contents

- [`schema/transport-packet.schema.json`](schema/transport-packet.schema.json) — required envelope fields + optional `scaffold_gloss` for hybrid mode (ADR-0004)

Validation in reference code: `lexicor.packet.validate_packet_envelope` and `build_packet` / `decode_packet_to_graph`.
