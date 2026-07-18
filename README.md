# IntentGraph

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![Patent Pending](https://img.shields.io/badge/patent-pending-orange.svg)](#patent-notice)

**Patent Pending** — U.S. Provisional Patent Application No. 64/042,667 (filed 2026-04-17).

Official **IntentGraph** JSON Schema, transport packet envelope, ontology vocabulary, and matching specs — the open wire formats for canonical semantic IR in multi-agent systems.

This repository is schemas and specifications only. The Lexicor reference implementation, hosted API, and commercial products are separate.

## Contents

| Path | What it is |
| --- | --- |
| [`packages/ir-schema/`](packages/ir-schema/) | IntentGraph JSON Schema + examples |
| [`packages/packet-schema/`](packages/packet-schema/) | Transport packet envelope schema |
| [`packages/ontology-core/`](packages/ontology-core/) | Bootstrap ontology vocabulary |
| [`packages/symbol-tables/`](packages/symbol-tables/) | Symbol table format + `core-sym-1` baseline |
| [`docs/spec/ir.md`](docs/spec/ir.md) | IntentGraph IR specification |
| [`docs/spec/codec-packet.md`](docs/spec/codec-packet.md) | Line codec + packet envelope |
| [`docs/spec/normalization.md`](docs/spec/normalization.md) | Deterministic normalization |

## Quick validate

```bash
pip install check-jsonschema
check-jsonschema \
  --schemafile packages/ir-schema/schema/intent-graph.schema.json \
  packages/ir-schema/examples/schedule-followup.json
```

## License

Apache License 2.0 — see [`LICENSE`](LICENSE) and [`NOTICE`](NOTICE).

## Patent notice

This work is covered by **U.S. Provisional Patent Application No. 64/042,667** (filed 2026-04-17). Patent Pending.

## Links

- Product site: [lexicor.io](https://lexicor.io)
- Maintainer: [Lexicor AI](https://github.com/Lexicor-AI)
