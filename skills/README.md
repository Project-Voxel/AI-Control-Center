# AI Control Center — Skills Index

**Library:** 1.0.0 | **Concept:** v0.3.0 | **Date:** 2026-12-14
Canonical instruction-only Agent Skills. ACC is a repository for human coordination, not a standalone application. Gemini excluded.

| ID | Skill | Use |
|---|---|---|
| ACC-SK01 | [project-coordinator](project-coordinator/SKILL.md) | Task planning, ownership and dependencies |
| ACC-SK02 | [unreal-engine](unreal-engine/SKILL.md) | Engine-wide structure, subsystems and native editor workflows |
| ACC-SK03 | [unreal-blueprints](unreal-blueprints/SKILL.md) | Blueprint graph design and validation |
| ACC-SK04 | [unreal-cpp](unreal-cpp/SKILL.md) | Native Unreal C++ and module review |
| ACC-SK05 | [world-building](world-building/SKILL.md) | Levels, landscapes, streaming and traversal |
| ACC-SK06 | [game-design](game-design/SKILL.md) | Gameplay systems, rules and progression |
| ACC-SK07 | [blender](blender/SKILL.md) | Modeling, UVs, rigging, animation and export; MCP HOLD |
| ACC-SK08 | [asset-management](asset-management/SKILL.md) | Provenance, ownership and asset transfer |
| ACC-SK09 | [mcp-integration](mcp-integration/SKILL.md) | Existing MCP/ACP compatibility and safety gates |
| ACC-SK10 | [github-management](github-management/SKILL.md) | GitHub inventory, version control and reviews |
| ACC-SK11 | [quality-assurance](quality-assurance/SKILL.md) | Reproducible tests and defect evidence |
| ACC-SK12 | [security](security/SKILL.md) | Permissions, privacy, routes and trust boundaries |
| ACC-SK13 | [performance](performance/SKILL.md) | Profiling and evidence-based optimization |
| ACC-SK14 | [storage-management](storage-management/SKILL.md) | SSD, binary locking, synchronization and recovery |
| ACC-SK15 | [documentation](documentation/SKILL.md) | Versioned documentation and requirements traceability |
| ACC-SK16 | [ai-collaboration](ai-collaboration/SKILL.md) | Human-directed cross-client handoffs and review |

## Selection
Start with the approved task and select the most specific skill. Combine at human direction when needed: project-coordinator for planning, game-design for mechanics, unreal-blueprints or unreal-cpp for implementation planning, quality-assurance for evidence, ai-collaboration for handoff. Security and repository rules apply even when those skills are not explicitly selected. Use only necessary skills; no automatic agent delegation. A skill is instructions, not access, approval or a specialist AI instance.

## Use and maintenance
- [Client usage guide](USAGE.md): canonical copy, manual use, supported native discovery/import.
- [Official standards and compatibility](../docs/research/AGENT_SKILLS_COMPATIBILITY.md).
- [Validation plan](../docs/testing/SKILLS_VALIDATION_PLAN.md).
- [Master project instructions](../docs/MASTER_PROMPT.md), [task packet](../docs/specifications/COORDINATION_CONTRACTS.md).

All 16 folders contain only SKILL.md, with required YAML fields and optional string metadata. No executable files, preapproved tools, hooks, plugins or MCP configurations. Version changes are reviewed and committed here; selected local copies must be compared to the same approved Git revision. Do not edit copies as independent sources. Actual account eligibility, discovery, import and behavioral tests remain NOT TESTED. License decision remains OPEN; no new license granted.
