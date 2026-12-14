# ChatGPT Desktop MCP — Extended Feasibility Research v1.0

**Date:** 2026-12-14 | **Concept baseline:** v0.2.3 | **Starting checkpoint:** 4897d86a4dafc13accc950f9b2b81e51e768a80cb7401c93a199695cd83aac34
**Disposition:** documentary feasibility GO; runtime qualification OPEN; all tests NOT TESTED; no implementation or connection authorized. Blender execution remains HOLD; source prerequisite BLOCKED. Gemini excluded.

## 1. Executive conclusion
The new ChatGPT desktop app on Windows/macOS includes Chat, Work and Codex. Its documented MCP transport support offers a credible existing client for local editor tools. Unreal MCP (UE 5.9) and Blender Lab MCP have compatible transport candidates, but no direct end-to-end Desktop interoperability has been demonstrated here. AI Control Center is a GitHub coordination repository. Human developers use existing clients and record approved tasks, context, asset ownership and evidence; no custom UI, agent engine or application is planned. No provider is selected.

## 2. Source and product-surface boundaries
All claims are documentary; see [source register](SOURCE_REGISTER.md) and [dated evidence](SOURCE_EVIDENCE_SNAPSHOTS.md). S32, S33, S10, S01, S38–S42 were reviewed on 2026-12-14; S40 Blender README and S04 project warning are official indexed excerpts only; direct access failed again. S01 and S41 disagree on default plugin/server activation; do not infer actual settings from either page.

| Surface | Documented transport / access | Limitation |
|---|---|---|
| New ChatGPT Desktop, Codex host | Local STDIO and Streamable HTTP; shared configuration with CLI/IDE [S32,S38,S39] | Verify actual app build, account, mode, local executor, tool availability and policy; not every Chat/Work thread is a local Codex thread |
| ChatGPT Desktop local plugin | Local MCP apps can run on desktop [S33] | Plugin installation, authorization, account/role/surface eligibility separate; local app not available on web/mobile merely by saving plugin |
| Codex CLI/IDE | Same-host shared MCP config [S32] | No assumption that another machine, WSL instance or account shares it |
| ChatGPT Classic | Previous desktop app, may coexist [S39] | New agent features may require new app; inventory exact build |
| ChatGPT Web | Remote MCP plugins or supported secure tunnel [S10,S32] | Does not read local Codex config; no direct desktop loopback |
| Work Cloud with local computer access | Cloud coordinator and separately governed local executor [S32] | Cloud containers retain cloud policy; local connectivity not automatic; local command/plugin hooks unsupported in cloud orchestration; consumer hooks unavailable in this feature |
| OpenAI Responses API | Remote MCP or supported tunnel [S11] | Separate API authorization/billing, not desktop session reuse |

The shared configuration applies to the same Codex host; do not infer cross-PC synchronization or shared conversational history. Desktop-only plugin publication eligibility is separate (S34); GitHub marketplace import can label MCP-bundled plugins Desktop only (S42). No plugin publication, marketplace, external website, tunnel, account changes or new subscriptions proposed for initial evaluation.

## 3. Transport compatibility and topology
| Target | Server side | Desktop candidate | Evidence state |
|---|---|---|---|
| Unreal Editor 5.9 | Streamable HTTP (also SSE); editor process; default loopback endpoint | Streamable HTTP in the same execution environment | Protocol match on paper; NOT TESTED |
| Blender Lab | Python MCP process via STDIO; local TCP bridge to Blender add-on | STDIO process started by approved local client | Protocol match on paper, INDEX; exact package/source BLOCKED; execution HOLD |
| Blender optional HTTP mode | Upstream local LLM guide [S27] | Streamable HTTP only if exact selected server supports it | Historical INDEX; OPEN; not preferred |

Unreal's inbound editor MCP server is not the separate outbound MCP Client Toolset plugin. Unreal Assistant hosts supported ACP agents such as Codex and Claude Code, not proof of an embedded ChatGPT Desktop client. Do not equate MCP (tool protocol) and ACP (agent integration). Desktop can potentially connect externally to the editor without using Assistant. No custom bridge required for a transport match; a future control boundary may still be necessary.

```mermaid
flowchart TD
  H[Human developer] --> D[Local Desktop / approved agent mode]
  D -->|Approved model requests and scoped data| M[Approved AI provider]
  D -->|Local Streamable HTTP| U[Unreal MCP in isolated editor]
  D -->|Local STDIO| B[Blender MCP process - HOLD]
  B -->|Local TCP| A[Blender add-on - HOLD]
  H --> C[GitHub ACC documentation and human task records]
  C --> S[Reviewed task, asset and evidence records]
  S --> G[GitHub and future restricted asset store]
```

Replicate this logical topology per development PC, not a direct LAN bridge. No shared tokens, no raw MCP endpoints exposed to another PC. GitHub/asset storage is a separate approved data path. Local tools can still send selected context to cloud models; local transport is not offline inference, private-by-default storage or proof of zero data egress. Treat screenshots, instance metadata, paths, scene details and code as classified inputs. Do not assume a ChatGPT model can see the screen or control arbitrary GUI via MCP alone.

## 4. Unreal capability analysis
S01 documents actor inspection/editing, Blueprints and UMG, materials, MetaSounds, PCG, Niagara, Sequencer, Slate inspection, profiling and automation. Availability depends on registered toolsets; these are vendor capabilities, not proven Desktop features or a promise of generated game quality. UE 5.9 is the documentation target, not a required project version.

- Server is experimental, lacks native authentication, uses origin checks and is intended for same-machine access. Local processes remain a risk. Verify actual bind address and listener, including other project/plugin settings. Never broaden bind/origins or forward the raw listener across LAN, WSL/VM or Internet.
- S01 says plugin and auto-start are enabled by default; PCG guide S41 describes the opposite. Treat defaults as inconsistent documentary evidence. Inspect exact version and settings only with future approval; prefer explicit controlled start/stop and narrow individual toolsets rather than all toolsets.
- Tool search is enabled by default per S01. It exposes discovery meta-tools and a general dispatcher. A client allowlist that permits the generic dispatcher does not restrict its target arguments. For a future read-only trial, first prove effective operation-level restriction (narrow server-side registered toolset, or separately approved enforceable mediation and isolation); block general dispatch and arbitrary Python unless separately authorized. Do not mistake discovery or read-only annotations for enforced authorization.
- Each editor has distinct server instance/port. Check identity, engine and project before every write; never publish raw folders/PIDs from initialization metadata. Serialize tool calls per editor; record uncertain timeout/cancellation state, re-inspect and reconcile before retry, no blind replay. A cached catalog is not proof of live connectivity. Reconnect and verify instance after restart.
- First qualifying workflow: list permitted capabilities and inspect a synthetic scene without writes; compare actual state to baseline. Later, with separate approval, a single reversible edit in a disposable copy followed by independent validation and restore. No production automation now.

## 5. Blender capability and safety
S40 and S06 indexed upstream material establish a client-to-process STDIO path and TCP bridge. S04 recommends isolation because code can affect files and transmit data. Previous [Blender research](BLENDER_LAB_MCP_RESEARCH.md) records package/version observations, v1.0.3 indexed release and minimum Blender 5.1; do not treat these as selected artifacts. Direct S04 and S40 retrieval failed again; no source checkout, exact tag, package or dependency verification. No change to AI-T13/B-T01 BLOCKED.

Documented/indexed candidates include documentation lookup, scene/object inspection, dependency/path information, screenshots, rendering and code execution. A general code execution tool cannot be certified read-only by a prompt, name filter or client approval. A local STDIO server can launch subprocesses and read data under its OS identity; its add-on bridge is a separate trust boundary. The upstream weak sandbox is not containment. Do not run on production host or mount production SSDs. If source/provenance is later cleared, evaluate within a disposable isolated environment with synthetic assets, low privilege, no host shares/credentials, approved narrowly restricted egress and independently tested boundary. If the necessary Desktop/model access cannot be safely reconciled with isolation, remain HOLD or use manual Blender. No export automation or Unreal handoff established; use reviewed exports only after separate approval.

## 6. Desktop configuration capability (research only)
S32/S38 describe Settings > MCP servers, connection transport selection, restart and discovery; local Codex configuration and trusted-project overrides; local executor selection; environment variables, timeouts, tool filtering and per-tool approval. These are configuration concepts, not instructions to activate or a config file. Do not install or add servers under this task.

| Control | Design recommendation / limitation |
|---|---|
| Host / environment | Explicit local host identity; Windows vs WSL vs guest VM are separate execution boundaries; verify effective origin of call |
| STDIO process | Approved pinned executable/dependencies, restricted OS identity, minimal inherited environment, no secrets in args/logs |
| HTTP | Loopback only; actual listening scope verified; authentication support in client does not add authentication to server |
| Tool exposure | Explicit permitted functions and argument scope, deny general execution/dispatcher for inspection; do not rely on hiding tools or annotations |
| Approval | Require human approval for sensitive actions; test effective policy for actual mode; never use blanket automatic approval as containment |
| Lifecycle | Disabled until approved, controlled startup/stop, bounded timeouts, no overlapping editor calls or automatic replay |
| Credentials | Per-user authorization; protected storage; no secret values in repo; local project config trusted/reviewed before use |
| Context & evidence | Data minimization, reviewed outbound payload, redact paths and images; preserve outcome, scope and rollback evidence |

Documented defaults such as local executor, 10s startup timeout and 60s tool timeout are client-reference values, not targets or observations of installed software. SDK/client versions and protocol revisions may differ. Do not interpret auth fallback, tool approval or enterprise-managed settings as automatically available/enforced on every account. No hook or client-side log is a complete audit trail; Work Cloud hook restrictions matter. Project governance needs an independently verifiable action/evidence record.

## 7. Team workflow and boundaries
Proposal: use existing Desktop/Codex/Claude tools per developer for authorized local actions; AI Control Center coordinates role, task ID, project/version, scope, capability, approval, asset lock, output manifest, review and evidence. Separate personal conversations and shared project records. No shared local config with credentials; review any future non-secret template before distributing it. Keep confidential game data in an approved restricted store, not this public repo. Independent backup and recovery remain open. No automatic AI-to-AI delegation or concurrent writes by multiple agents; each editor/asset has an accountable human owner. Verify provider routing excludes Gemini (including unknown fallback), account eligibility and costs.

## 8. Alternatives and proposed order
| Option | Value | Disposition |
|---|---|---|
| Existing Desktop local MCP | Single familiar client, avoids reinventing UI | First feasibility candidate, not chosen; Unreal synthetic read-only first after approval |
| Codex / Claude Code local | Existing coding agents; independent comparison | Alternative, keep available |
| Unreal Assistant ACP | Editor-native agent UI | Evaluate exact agent and provider, one editor per panel |
| Manual GitHub handoff | No custom client/bridge; use approved existing tools | Confirmed repository-only scope |
| Remote tunnel/Web | Remote access where supported | Not necessary for initial local design; raw unauthenticated editor endpoints never exposed |
| Manual Blender | Asset development without unrestricted AI code | Retain provisional alternative while MCP HOLD |

Proposed acceptance plan: [Desktop MCP validation subplan](../testing/CHATGPT_DESKTOP_MCP_VALIDATION_PLAN.md), refining RT-T03, not a new requirement. Map R-01,02,03,04,05,07,09,10,13,14,15 and existing AI risks; all acceptance decisions remain OPEN. See [traceability](../requirements/REQUIREMENTS_TRACEABILITY_MATRIX.md). No runtime gates passed.

## 9. Remaining gaps and decisions
Exact Windows app/Classic distinction, actual account entitlement, chosen execution mode and OS boundary on both PCs; Unreal exact version and effective toolsets/settings; actual MCP protocol negotiation, tool schemas, state/timeout behavior; enforced local authorization and restricted data egress; Blender full source/tag/package/bridge review; team licensing/budget/storage decisions. Do not claim production readiness, locally running inference or verified compatibility. No code, configuration, plugin, connection, installation, test or security setting change performed.

## Repository-only scope (v0.3.0)
Any native MCP connection is optional separately approved use of existing software, not development of an ACC connector. If native controls inadequate, use manual tools. Existing transport findings and test IDs retained; no interoperability proved.
