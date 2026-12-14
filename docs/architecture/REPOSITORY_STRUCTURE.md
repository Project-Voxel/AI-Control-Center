# Repository Architecture v0.2.3

Status: proposed structure, not implementation. Documentation inventory updated 2026-12-14 (audit remediation revision 1.1); concept baseline unchanged.

```text
AI-Control-Center/
├── .github/                 # future CI and collaboration configuration
├── AI/
│   ├── Providers/           # OpenAI, Anthropic, optional LocalAI; no Gemini
│   ├── Agents/
│   ├── Orchestration/
│   ├── Context/
│   ├── Memory/
│   └── CapabilityRegistry/
├── ControlCenter/           # UI, tasks and coordination
├── Integrations/
│   ├── UnrealEngine/        # Assistant, MCP, editor tools, compatibility
│   ├── Blender/             # MCP, add-ons, Python, compatibility (conditional)
│   └── GitHub/
├── Collaboration/           # users, roles, shared context, conflict management
├── Storage/                 # path configuration, asset registry, sync, backup
├── Security/                # auth, authorization, credential and audit interfaces
├── Automation/
├── Tests/
├── Tools/
├── Config/                  # templates only
├── docs/
│   ├── concept/
│   ├── architecture/
│   ├── PROJECT_STATUS.md
│   └── CURRENT_WORK_PLAN.md
├── AGENTS.md
└── README.md
```

Only documentation is created during initialization. Add module folders when their scope is approved. Avoid empty placeholders and duplicate responsibilities. Integrations own tool-specific adapters; AI orchestration owns task routing; Collaboration owns shared human workflow; Storage owns path and synchronization abstractions; Security policies apply across components.

## Logical architecture

```mermaid
flowchart TD
    A[Developer PC 1] --> C[AI Control Center]
    B[Developer PC 2] --> C
    C --> D[AI orchestration and capability registry]
    D --> E[External AI adapters]
    D --> F[Unreal editor AI integration]
    D --> G[Blender AI integration if supported]
    C --> H[Collaboration and asset coordination]
    H --> I[GitHub and selected asset store]
    F --> J[Local Unreal workspace]
    G --> K[Local Blender workspace]
```

The diagram is logical, not a hosting or network design. A local agent, shared service or hybrid topology may be selected later. Each PC can have configurable SSD roots. The actual Unreal game should retain standard engine layout (Content, Source, Config, Plugins, .uproject); whether it is held in a separate restricted repository is a team decision. Never commit actual game assets or private data to this public repository without explicit review.

## Validation gates
Verify editor/API capability and version compatibility, permission scope, reproducibility, binary asset locking, recovery from conflicts and backup restore before enabling writes. Establish licenses, tests, and an approved deployment architecture before implementation.

## Current documentation-only repository after coordination architecture design
This inventory is separate from the proposed module layout above. 39 Markdown files; no software modules or workflows. The original logical topology remains a proposal. Capitalized future Tests/ is distinct from current docs/testing/ planning documents; settle naming before implementation.

```text
AI-Control-Center/
├── AGENTS.md
├── CHANGELOG.md
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── README.md
├── SECURITY.md
├── SUPPORT.md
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
        ├── ARCHITECTURE_VALIDATION_PLAN.md
        ├── BLENDER_MCP_SAFETY_PLAN.md
        └── CHATGPT_DESKTOP_MCP_VALIDATION_PLAN.md
```

Local-first candidate routes now include ChatGPT Desktop MCP as well as Codex/Claude Code; Web and Work Cloud have distinct connectivity/policies. Unreal MCP is Experimental, not an authenticated remote service. Blender remains isolated-test HOLD. See [AI feasibility](../research/AI_FEASIBILITY_REPORT.md) and [traceability](../requirements/REQUIREMENTS_TRACEABILITY_MATRIX.md).

Desktop MCP research adds a local-client candidate with no approved transport/configuration. See [Desktop research](../research/CHATGPT_DESKTOP_MCP_RESEARCH.md). Keep editor access per PC and independent from shared asset storage; local model inference is not assumed. No implementation or topology decision.

## Coordination architecture refinement
[System architecture](SYSTEM_ARCHITECTURE.md) defines 12 logical responsibilities, not deployed services. Earlier conceptual module layout remains nonbinding. Client adapters reuse existing tools; no duplicated AI engine. Future physical source folders, stack and packaging remain OPEN, no empty folders created. See [decisions](ARCHITECTURE_DECISIONS.md).
