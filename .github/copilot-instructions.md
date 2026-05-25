# Copilot Instructions

This repository is a seed for a Microsoft Fabric build. Keep changes focused, reproducible, and organized by Fabric workload.

## Required Fabric Areas

The build may require implementation across:

- Lakehouse
- Eventhouse
- Real-time dashboard
- Activator
- Ontology
- Data agent

## Working Rules

- Treat INPUT_README.md as the initial source of truth until requirements are decomposed.
- Prefer checked-in definitions, scripts, notebooks, and documentation that can recreate Fabric items.
- Keep workload-specific artifacts under matching folders when implementation begins.
- Document assumptions and decisions in docs/decisions.md when they affect architecture or deployment.
- Avoid committing secrets, tokens, tenant-specific credentials, or generated local state.

## Fabric Notes

- Use Fabric REST APIs or MCP tools when they provide reproducible item definitions.
- For notebooks, keep source notebooks and any conversion scripts explicit.
- For Eventhouse and real-time components, document KQL database, table, stream, and dashboard dependencies.
- For ontology and data agent work, capture identifiers, grounding sources, and evaluation examples.
