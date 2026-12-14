# Repository Structure v0.3.0

**Concept:** v0.3.0 | **Date:** 2026-12-14 | **Status:** repository-only direction confirmed; procedures proposed where not approved.

AI Control Center (ACC) is a central GitHub repository for human coordination of AI-assisted game development, not a standalone application. No custom dashboard, AI engine, router, SDK adapter, database, backend, installer or updater is planned. No software, connection, settings change or runtime test is authorized by this revision.

## Actual inventory
59 Markdown files (39 earlier documents + 16 skill files + 4 supporting documents). Existing names retained to avoid broken references; architecture means organization of documentation and human workflow, not software. All proposed source/module folders from the earlier design are removed from the active plan.

```text
AI-Control-Center/
├── AGENTS.md
├── CHANGELOG.md
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── README.md
├── SECURITY.md
├── SUPPORT.md
├── skills/
│   ├── README.md
│   ├── USAGE.md
│   ├── project-coordinator/SKILL.md
│   ├── unreal-engine/SKILL.md
│   ├── unreal-blueprints/SKILL.md
│   ├── unreal-cpp/SKILL.md
│   ├── world-building/SKILL.md
│   ├── game-design/SKILL.md
│   ├── blender/SKILL.md
│   ├── asset-management/SKILL.md
│   ├── mcp-integration/SKILL.md
│   ├── github-management/SKILL.md
│   ├── quality-assurance/SKILL.md
│   ├── security/SKILL.md
│   ├── performance/SKILL.md
│   ├── storage-management/SKILL.md
│   ├── documentation/SKILL.md
│   └── ai-collaboration/SKILL.md
└── docs/
    ├── CURRENT_WORK_PLAN.md
    ├── MASTER_PROMPT.md
    ├── PROJECT_STATUS.md
    ├── ROADMAP.md
    ├── architecture/
    │   ├── ARCHITECTURE_DECISIONS.md
    │   ├── CLIENT_COORDINATION_ARCHITECTURE.md
    │   ├── DEPLOYMENT_SECURITY_ARCHITECTURE.md
    │   ├── REPOSITORY_STRUCTURE.md
    │   └── SYSTEM_ARCHITECTURE.md
    ├── concept/MASTER_CONCEPT.md
    ├── governance/
    │   ├── AUDIT_REMEDIATION_REGISTER.md
    │   ├── LICENSE_DECISION.md
    │   └── REPOSITORY_PROTECTION_REVIEW.md
    ├── policies/STORAGE_POLICY.md
    ├── requirements/
    │   ├── PROJECT_REQUIREMENTS.md
    │   ├── PROJECT_SCOPE.md
    │   └── REQUIREMENTS_TRACEABILITY_MATRIX.md
    ├── research/
    │   ├── AGENT_SKILLS_COMPATIBILITY.md
    │   ├── AI_FEASIBILITY_REPORT.md
    │   ├── BLENDER_LAB_MCP_RESEARCH.md
    │   ├── CHATGPT_DESKTOP_MCP_RESEARCH.md
    │   ├── INTEGRATION_RISKS.md
    │   ├── SOURCE_EVIDENCE_SNAPSHOTS.md
    │   └── SOURCE_REGISTER.md
    ├── specifications/
    │   ├── AI_INTEGRATION_SPEC.md
    │   ├── ASSET_PIPELINE.md
    │   ├── COLLABORATION_SPEC.md
    │   ├── COORDINATION_CONTRACTS.md
    │   └── SYNCHRONIZATION_SPEC.md
    └── testing/
        ├── AI_INTEGRATION_VALIDATION_PLAN.md
        ├── SKILLS_VALIDATION_PLAN.md
        ├── ARCHITECTURE_VALIDATION_PLAN.md
        ├── BLENDER_MCP_SAFETY_PLAN.md
        └── CHATGPT_DESKTOP_MCP_VALIDATION_PLAN.md
```

## Folder responsibility
Root: entry point, instructions, contribution, conduct, support, security and changelog. Concept/requirements: direction, scope, traceability. Architecture: operating model, handoffs, decisions and existing-tool boundaries. Governance/policies: audit, license, protection, storage. Research: vendor evidence. Specifications: human coordination and native tool procedures, including task/specialist prompts in COORDINATION_CONTRACTS.md. Testing: existing-tool and team-procedure checks, not ACC application tests.

Use existing GitHub features only if approved. Add prompt folders only if actual documentation needs justify them. Confidential game source/assets belong in a separate approved restricted workspace, using Unreal's native Content, Source, Config, Plugins and .uproject layout. No automatic syncing, custom application, hosting or source code planned.

## Skills library
[Canonical library](../../skills/README.md) contains instruction-only Agent Skills. Client-specific discovery directories are not maintained as duplicate sources; reviewed manual copies/imports only after approval. No executables or ACC application.
