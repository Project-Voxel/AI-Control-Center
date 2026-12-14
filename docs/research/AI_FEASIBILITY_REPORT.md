# AI Integration Feasibility Report v1.3

**Date:** 2026-12-14 | **Baseline:** concept v0.2.3 | **Status:** documentary research, partial source access; all runtime tests NOT TESTED.
**Starting checkpoint:** b02a27480f0118d0b3eef6ac6b24510e09f0744e09382e43d91832d08a9007c4

## Executive decision
Technically promising, conditional GO for further design and approved isolated tests; NO-GO for production connections or implementation at this stage. Reuse editor-native facilities first. No Gemini, direct or fallback. No software or live connections were created. See [sources](SOURCE_REGISTER.md), [risk register](INTEGRATION_RISKS.md) and [validation plan](../testing/AI_INTEGRATION_VALIDATION_PLAN.md).

Evidence labels: DOCUMENTED = official documentation supports the claim; LIMITED = official indexed excerpt only or incomplete information; EXPERIMENTAL = vendor maturity designation, not our validation; OPEN = unknown; NOT TESTED = no local proof. No provider is selected or purchased.

## Capability matrix
| Candidate | Documented capabilities | Limits and maturity | Project suitability |
|---|---|---|---|
| Unreal Assistant, UE 5.9 | Editor panel can host Codex, Claude Code and other supported ACP agents; connects to one editor | External-agent mode experimental, disabled by default; capabilities differ by harness [S01,S02] | Primary candidate for editor workflow |
| Unreal MCP, UE 5.9 (Experimental) | Registered C++/Python tools and resources; external MCP clients; per-editor configuration | Entire feature Experimental; APIs/formats may change; no prompts; no authentication; serialized calls [S01] | Conditional local candidate |
| Unreal 5.9 experimental toolsets | World Partition, Data Layers, source control, input, navigation, UI tools, Fab and profiling capabilities | Exact operations depend on plugins, version, permissions; Fab rights and costs require review [S02] | Evaluate individual toolsets, not all by default |
| Unreal Python | Editor automation and extensible tools | Expanded scripting experimental in 5.9; not a runtime game scripting commitment [S01,S02,S03] | Use only where native tools insufficient |
| Blender Lab MCP | Indexed official Lab material describes add-on and execution of AI-generated Python | Released per Lab listing; v1.0.3 latest indexed release; arbitrary code can remove or disclose data; exact tag and full source remain unverified [S04–S07,S20,S29] | Research only; production HOLD |
| Blender core AI | May 2026 Foundation statement and June guidelines indicate no planned generative art/mesh functionality | LIMITED; do not generalize to all AI/ML features or third-party add-ons [S08,S09] | Manual asset workflow remains viable |
| ChatGPT Web / custom MCP | Remote MCP workflow or supported secure tunnel | Web does not read local Codex configuration; account/workspace eligibility and permissions apply [S10,S32] | Human planning/review; remote route conditional |
| ChatGPT Desktop | Local MCP via STDIO or Streamable HTTP; configuration shared with Codex CLI/IDE | Local execution and account/workspace eligibility required; no automatic web/mobile availability; tool-side containment not guaranteed [S32,S33] | Additional local candidate; NOT TESTED |
| ChatGPT Work | Hosted Work uses plugin remote tools; local computer access with Work Cloud has separate executor/policies | Local/cloud capability and connectivity differ; local settings and permissions do not transfer automatically; hooks limitations [S32] | Conditional; verify exact execution surface |
| OpenAI Responses API | Remote MCP or supported Secure MCP Tunnel, configurable approval [S11] | API credentials, cost, data handling and connectivity needed; no implicit access to desktop loopback | Vendor reference only; no ACC API service planned |
| Codex CLI/IDE | MCP stdio and Streamable HTTP, configurable tools/timeouts [S12] | Workspace and sandbox approval controls; local vs remote execution differs | Strong candidate for local code/editor tasks |
| Codex SDK/app server | Programmatic local threads and custom clients [S13] | TypeScript library requires Node 18+; former codex mcp-server command removed according to current SDK docs | Reference only; no custom orchestration or SDK adapter planned |
| Claude / Claude API | Model/API features and agent capabilities [S14] | Access, costs and data permissions separate from editor | Existing Claude use candidate; API reference only |
| Claude Code | MCP, repository coding and permission controls [S15,S16] | Workspace trust and permissions do not replace tool-side safety | Strong alternative local agent |
| Claude Agent SDK | Python/TypeScript embedding, tools, hooks, permissions [S17] | Third-party use of claude.ai login/rate limits requires prior approval; use authorized API authentication | Future orchestration candidate |
| MCP | Open protocol for tool/resource/prompt interfaces; authorization evolving [S18] | Version/transport/capability mismatch, no automatic security or shared memory | Existing tool interoperability candidate |

## UE version strategy
5.9 is the documentation target for the cited features, not a mandatory project engine version or a claim that every UE5 release supports them. Confirm exact installed engine, plugin versions, platform, agent versions and project compatibility. Discover tool names and supported operations at runtime after authorization. The cited Unreal Insights, UI and new production toolsets are experimental; do not enable all toolsets or migrate a production project simply to obtain AI functionality. In-game NPC AI is separate and outside scope.

## Integration topology proposal
Each development PC owns its local editor, local agent process and configurable SSD workspace. An approved local ChatGPT Desktop, Codex or Claude Code client may connect to that PC's Unreal MCP, with reviewed tool allowlists and approval. Humans use the ACC GitHub repository for task records, approved context and evidence references; ACC is not a running coordinator or proxy. Shared GitHub/asset storage is separate from the editor endpoint and remains undecided. Do not expose unauthenticated Unreal or Blender endpoints to LAN/public internet; remote access is not part of this design; use approved existing local tools or manual workflows. No network or hosting selection is approved.

## Practical task allocation
ChatGPT/Claude: human-directed concept, requirements, review and planning. Codex/Claude Code: C++, documentation, builds and tests after approval. Unreal Assistant/MCP: editor inspection and approved reversible operations. Blender: manual asset authoring by default; experimental AI only on disposable copies after safety review. AI Control Center: coordination, capability inventory, task ownership, conflict handling and evidence. No claim of autonomous end-to-end game creation or reliable automatic Blueprint generation.

## Commercial and privacy constraints
ChatGPT/API billing is separate [S19]; verify actual per-user entitlements before selection. Claude Agent SDK authentication restrictions are documented [S17]. Obtain team approval for account ownership, budget caps, model terms, data retention and confidentiality. Review generated content, Fab/third-party asset licenses and provider terms before distribution. No subscription costs, provider plan availability or local hardware compatibility verified for either developer.

## Open decisions and next gate
Select exact UE and Blender versions; confirm native Assistant backend/routing excludes Gemini or disable the unverified route; choose initial Codex or Claude Code candidate; agree workspace identities, asset store and backup; define approved tool subset and test dataset. Blender source pages failed direct retrieval, so full-text source prerequisite remains BLOCKED; release/add-on compatibility and safety remain NOT TESTED. See validation plan. No runtime gate is passed.

## Blender research update — v1.1
See [extended Blender report](BLENDER_LAB_MCP_RESEARCH.md) and [safety qualification plan](../testing/BLENDER_MCP_SAFETY_PLAN.md). Minimum Blender 5.1, separate add-on/server/client, upstream Python execution warnings and weak-sandbox limitations are supported by official indexed content. Source version discrepancy requires actual package validation. Production HOLD unchanged; no runtime qualification.

## Audit update — v1.2
ChatGPT Desktop is an additional local candidate, not a proof of integration. Current official MCP guide S32 distinguishes Desktop, CLI/IDE, Web and Work Cloud. Desktop configuration is shared with Codex; local plugins are documented separately (S33); public desktop-only plugin submissions have eligibility constraints (S34). Do not build a public plugin or remote bridge merely to reach local editors. Prefer evaluated existing local tools; confirm each account, operating system, desktop version, executor, approval scope and MCP transport. Never connect Blender until B-G0 and safety gates are satisfied. Unreal MCP is explicitly Experimental as a whole; availability in UE 5.9 is not a production assurance. See [dated evidence](SOURCE_EVIDENCE_SNAPSHOTS.md), [traceability/RT-T03](../requirements/REQUIREMENTS_TRACEABILITY_MATRIX.md) and [audit register](../governance/AUDIT_REMEDIATION_REGISTER.md). No software, connections or tests executed.

## Desktop integration update — v1.3
[Desktop research](CHATGPT_DESKTOP_MCP_RESEARCH.md) distinguishes new app/Classic and actual local/cloud executor; Unreal HTTP and Blender STDIO are transport matches on paper, not tested interoperability. Unreal default activation guidance conflicts (S01,S41); verify actual state. Default tool search includes general dispatch, so tool-name filtering alone is insufficient for operation-level security. See [Desktop subplan](../testing/CHATGPT_DESKTOP_MCP_VALIDATION_PLAN.md), 18 RT-T03 subcases. Blender S04/S40 direct access failed again; AI-T13/B-T01 BLOCKED and execution HOLD. All runtime tests NOT TESTED.

## Repository-only scope (v0.3.0)
Vendor APIs, SDKs and app-server research retained solely as reference evidence; none is a planned ACC component. ACC is a GitHub repository, not a standalone application, custom UI, router, adapter, backend or database. Human handoffs and native permissions replace custom orchestration. Existing source access, version caveats and HOLD/NOT TESTED states unchanged.
