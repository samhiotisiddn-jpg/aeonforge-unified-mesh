# AeonForge Unified Mesh

This repository documents and develops the core smart RL / ML / AZR / MCP protocol concepts for the FractalMesh ecosystem.

## Repository map

- `ARCHITECTURE.md` — primary architecture and protocol design.
- `.github/` — repository automation configuration.
- `LICENSE` — project licensing.

## Working with the repository

There is no root `package.json` or Python package manifest at present, so no standard install, build or test command is declared. Read `ARCHITECTURE.md` before adding executable components and add a reproducible test harness with any new implementation.

## Integration boundary

This repository is a protocol/design component, not proof that every described provider or runtime is deployed. The IronVision Nexus integration registry is the shared application-side place for provider readiness. Keep provider credentials out of Git, and distinguish a documented capability from a connected and verified service.

## Operational rules

- Preserve existing architecture and licensing.
- Prefer explicit schemas and versioned contracts.
- Require provenance for external data and deterministic tests for protocol changes.
- Do not treat RL/ML labels or research terminology as evidence of a production implementation.
