# `ontology-core`

Stable **namespace registry** and bootstrap vocabulary for MVP graphs (`core.*`, `domain.*`).

**Boundary:** Ontology semantics and compatibility hints — no LLM or transport adapters here.

## Contents

| File | Description |
|---|---|
| [`vocabulary/core-v1.json`](vocabulary/core-v1.json) | Bootstrap vocabulary — entity types, intent types, predicate symbols, and constraint kinds. Used in [`packages/ir-schema/examples/`](../ir-schema/examples/) and [`datasets/gold/v1/`](../../datasets/gold/v1/). |
| [`vocabulary/core-v2.json`](vocabulary/core-v2.json) | Extended vocabulary — adds healthcare, finance, legal, HR, and IT/DevOps intent types, entity types, and predicates beyond the original enterprise-workflow set in `core-v1`. |

Neither file is a runtime validator; JSON Schema under `ir-schema` remains authoritative for document shape. `core-v2` is the recommended vocabulary for new IntentGraph instances that span multiple domain verticals.

**Related:** [IR specification](../../docs/spec/ir.md), [`intent-graph.schema.json`](../ir-schema/schema/intent-graph.schema.json).
