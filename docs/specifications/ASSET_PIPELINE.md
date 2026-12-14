# Asset Pipeline Specification

**Baseline:** concept v0.2.3 | **Document revision:** 1.0-draft | **Date:** 2026-12-14

Design and planning only. Proposed controls are not implemented or verified. Team approval is required before implementation.

## Proposed lifecycle
Create source in Blender or approved tool → register asset → export using approved profile → validate → stage and lock → import into Unreal → review in editor → commit/publish version → record provenance. Blender is provisional; the pipeline must allow alternative approved authoring tools.

## Asset record
Asset ID, category, owner, source reference, source version, export version, format, tool versions, dimensions/units, coordinate convention, material and texture references, dependencies, rights/provenance, validation status and destination reference. AI-assisted content records permitted provider/tool and applicable rights; no private prompts in public logs.

## Validation checkpoints
Check naming, source integrity, scale/orientation, mesh topology, UVs, normals, texture dependencies, material mapping, collision, LODs, animation rig and skeleton where relevant. Define thresholds per asset type with the team. Evaluate FBX, glTF or other supported formats against selected versions; no format is mandated yet. Keep editable source distinct from derived artifacts.

## Change and recovery
Use approved binary locking; preserve prior source and imports; avoid overwriting engine-generated assets without review. If import fails, retain source and logs, revert staged change, and mark BLOCKED or FAIL. Do not distribute proprietary assets in this public repository.

## Acceptance
Representative static mesh, material/texture, rigged/animated asset if in scope, repeat import, missing dependency, invalid units, license review, conflicting edit and restoration. Record exact versions and reproducible export/import settings before qualification.
