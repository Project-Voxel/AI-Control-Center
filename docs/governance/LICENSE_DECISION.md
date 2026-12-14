# License Decision Record

**Baseline:** concept v0.2.3 | **Document revision:** 1.0-draft | **Date:** 2026-12-14

Repository coordination documentation. Proposed procedures and existing-tool controls require team approval and separate verification.

**Decision ID:** ADR-LIC-001 | **Status:** OPEN — no license selected.

## Context
AI Control Center is publicly visible but may coordinate proprietary game development and use third-party tools, assets and AI-generated material. Public visibility alone does not grant a general open-source license. No new license is granted or selected by this document.

## Options for team review
| Option | Considerations |
|---|---|
| MIT / BSD-style | Permissive reuse; evaluate attribution and warranty terms |
| Apache-2.0 | Permissive with express patent provisions and notices |
| GPL-family | Copyleft obligations; assess distribution and compatibility |
| Proprietary or restricted licensing | Requires appropriate rights and terms; public visibility may be unsuitable |
| Separate documentation and game/asset licenses | Clarifies distinct rights but increases governance complexity |

## Decision prerequisites
Identify rights holders and contributor terms; decide public/private boundaries; review Unreal Engine, Blender, provider and dependency terms as applicable; assess distribution, patent, trademark, attribution, AI output and asset provenance concerns. Seek legal review if needed. No option is endorsed or adopted here.

## Approval and follow-up
Authorized rights holders must record selected license(s), scope, compatibility review and approval. Only then add the exact license text and notices in an appropriate path. Until then avoid licensing claims, redistribution promises and unreviewed external contributions. Actual proprietary game assets remain outside this public repository unless explicitly reviewed.

## Repository-only scope (v0.3.0)
ACC contains documentation, prompts and coordination records, not a software product. Repository license remains OPEN; game code, assets, external tools and AI outputs have separate rights. No license selected or changed.
