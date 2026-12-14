# Repository Architecture v0.2.3

Status: proposed structure, not implementation.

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
