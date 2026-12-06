# Architecture: shared core and explicit profiles

## Ownership model

1. **Core** owns provider-neutral infrastructure primitives, stable contracts, validation semantics, and shared lifecycle behavior.
2. **Profiles** declare composition, policy overlays, defaults, integrations, and capability availability for a consuming ecosystem.
3. **Adapters** translate provider-specific APIs and data into core contracts. Provider-specific behavior does not leak into core semantics.
4. **Consumers** integrate through versioned contracts and pin the core revision they consume.

## Profiles

- **OSP**: OpenOS Project composition and policy.
- **OOC**: OpenOS Project Ecosystem composition and policy.
- **FSA**: Fork-Sync-All composition and orchestration integration.

A profile may extend configuration, but cannot redefine a core contract incompatibly. Conflicts must be explicit and validation must fail closed for unresolved conflicts.

## Profile contract

Each profile declares a stable ID, schema version, profile revision, core compatibility range, capability declarations, dependencies, policy overlay references, and integration points. A capability declaration is descriptive metadata, not proof of implementation or authorization.

## Integration boundaries

- FSA's canonical engine catalogue remains in FSA under issue #1168. This repository is not a second engine registry.
- FSA #1011 remains the sole global authorization authority. This repository cannot grant permissions or issue authorization receipts.
- Mutation plans/execution remain with the existing FSA mutation owner (#1240) and provider writers.
- Evidence and operation identity reuse FSA #1237/#1248 contracts where integrated.

## Migration policy

Inventory before moving or replacing existing code. Preserve licenses, attribution, source revisions, and history where practical. Migrations begin as read-only reports and reviewed plans; they do not silently overwrite existing profile implementations.

## Current maturity

The profile files in this repository are initial structural fixtures. They do not assert that the listed ecosystems have complete or production-ready integrations.
