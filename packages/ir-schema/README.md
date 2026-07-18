# `ir-schema`

Machine-readable definitions for the **canonical semantic IR** (IntentGraph and constituent objects).

## Contents

- `schema/` — JSON Schema documents (`intent-graph.schema.json` is the root document for MVP; `provenance-record.schema.json` is the standalone provenance shape; `tool-calendar-request.v1.schema.json` describes MVP tool egress JSON)
- `examples/` — Valid example instances for tests and documentation (including `provenance-record.json` validated against the provenance schema)

## Usage

Validate instances with any JSON Schema Draft 2020-12 tool, for example:

```bash
pip install check-jsonschema
check-jsonschema --schemafile packages/ir-schema/schema/intent-graph.schema.json packages/ir-schema/examples/schedule-followup.json
```

## Human-readable spec

See [docs/spec/ir.md](../../docs/spec/ir.md).
