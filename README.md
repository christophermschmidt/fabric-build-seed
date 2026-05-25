# Fabric Build Seed

A public seed repository for an upcoming Microsoft Fabric build.

This repo is intentionally lightweight. Start by placing the complete build prompt in [INPUT_README.md](INPUT_README.md), then use it as the source of truth for planning and implementation.

## Fabric Capabilities

The build is expected to use these Fabric skills and workloads:

- Lakehouse
- Eventhouse
- Real-time dashboard
- Activator
- Ontology
- Data agent

## Starting The Build

1. Paste the complete prompt into [INPUT_README.md](INPUT_README.md).
2. Keep requirements, acceptance criteria, data sources, and constraints in that file until they are split into implementation docs.
3. Create issues or tasks from the prompt once the scope is stable.
4. Keep generated artifacts, notebooks, definitions, and deployment scripts organized by workload.

## Suggested Structure

```text
.
|-- INPUT_README.md
|-- docs/
|   |-- architecture.md
|   |-- requirements.md
|   `-- decisions.md
|-- fabric/
|   |-- lakehouse/
|   |-- eventhouse/
|   |-- realtime-dashboard/
|   |-- activator/
|   |-- ontology/
|   `-- data-agent/
`-- scripts/
```

Folders can be added as the implementation begins.
