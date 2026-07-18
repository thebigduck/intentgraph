# Symbol tables

Versioned mappings for compact codecs (predicate tokens, line markers, Han glyphs).

## Layout

- [`data/core-sym-1.json`](data/core-sym-1.json) — MVP table aligned with [docs/spec/codec-packet.md](../../docs/spec/codec-packet.md)

## Supported tuples

The reference implementation accepts packets only when:

- `symbol_table_version` is `core-sym-1`
- `ir_version` is listed in `supported_ir_versions`
- `codec_name` is `lexicor-line-v1` and `codec_version` matches `codec_version` in the table (ADR-0008: unknown versions **fail closed**).

See `lexicor.packet.validate_packet_versions`.
