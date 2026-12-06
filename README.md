# Agnostic Infrastructure Core Engine

A provider-neutral infrastructure core with explicit OSP, OOC, and FSA profiles.

The core owns shared contracts and reusable infrastructure behavior. Profiles compose that core with profile-specific policy, defaults, integrations, and capability declarations. Profiles must not fork or silently redefine core semantics.

## Repository structure

- `docs/architecture.md` — core/profile ownership and integration boundaries
- `schema/profile.schema.json` — versioned profile contract
- `profiles/osp/profile.json` — OpenOS Project profile
- `profiles/ooc/profile.json` — OpenOS Project Ecosystem profile
- `profiles/fsa/profile.json` — Fork-Sync-All integration profile

## Status

Architecture foundation only. The initial profiles are declarations/fixtures, not evidence that every capability is implemented or operational. See [issue #1](https://github.com/Interested-Deving-1896/Agnostic-Infrastructure-Core-Engine/issues/1).

## Safety

This repository is not FSA's engine registry, global authorization authority, or provider mutation engine. FSA retains its own canonical engine registry and #1011 authorization gate. Infrastructure changes require the owning writer and authorization at the mutation boundary.
