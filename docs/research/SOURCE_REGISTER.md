# Source Register — AI Feasibility v1.3

Access date: 2026-12-14. Official publisher material only. URLs are citations for documentary evidence, not proof of installation. FULL = page retrieved; INDEX = official search-index excerpt retrieved, full page not verified. Vendor pages may change; revalidate before approval.

| ID | Publisher / source | Access | Evidence scope |
|---|---|---|---|
| S01 | Epic, [Unreal MCP in Unreal Editor](https://dev.epicgames.com/documentation/unreal-engine/unreal-mcp-in-unreal-editor) | FULL | UE 5.9 entire feature Experimental; panel/client, local endpoint, no auth, serialization |
| S02 | Epic, [UE 5.9 release notes](https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-5-9-release-notes) | FULL | Experimental external ACP agents, toolsets, UI, Fab, Insights, Python |
| S03 | Epic, [Python with AI agents](https://dev.epicgames.com/documentation/en-us/unreal-engine/using-python-with-ai-agents-in-unreal-engine) | FULL; re-opened 2026-12-14 | Python editor scripting/toolsets |
| S04 | Blender, [Lab MCP server](https://www.blender.org/lab/mcp-server/) | INDEX; direct retrieval failed | Add-on and explicit unrestricted code/data risk |
| S05 | Blender, [Blender Lab](https://www.blender.org/lab/) | INDEX; direct retrieval failed | Lab listing labels MCP Released; general Lab roadmap caveat |
| S06 | Blender, [official Lab MCP repository](https://projects.blender.org/lab/blender_mcp) | INDEX; direct retrieval failed | Upstream project identity |
| S07 | Blender, [Lab MCP server source directory](https://projects.blender.org/lab/blender_mcp/src/branch/main/mcp) | INDEX | Arbitrary Python execution; no safety claim |
| S08 | Blender Foundation, [AI policies, May 1 2026](https://www.blender.org/news/upcoming-blender-development-fund-and-ai-policies/) | INDEX; direct retrieval failed | No generative core functionality planned in statement |
| S09 | Blender forum, [AI-enabled feature guidelines, June 2 2026](https://forum.blender.org/t/guidelines-for-ai-enabled-features/45354/1) | INDEX | Design guidance against generative art/mesh features; not a release guarantee |
| S10 | OpenAI, [Connecting custom MCP servers in ChatGPT](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt) | FULL | Remote custom MCP/tunnel; distinct from Desktop local executor; account/workspace policy |
| S11 | OpenAI, [MCP servers in API](https://developers.openai.com/api/docs/guides/tools-connectors-mcp) | FULL; re-opened 2026-12-14 | Remote MCP or supported secure tunnel, explicit approvals |
| S12 | OpenAI, [Codex MCP](https://learn.chatgpt.com/docs/extend/mcp?surface=cli) | FULL | Local/remote environments, stdio and Streamable HTTP |
| S13 | OpenAI, [Codex SDK](https://learn.chatgpt.com/docs/codex-sdk) | FULL | TypeScript SDK, app server, removed codex mcp-server command |
| S14 | Anthropic, [Claude platform features](https://platform.claude.com/docs/en/build-with-claude/overview) | FULL; re-opened 2026-12-14 | API/agent features and permission policies |
| S15 | Anthropic, [Claude Code MCP](https://code.claude.com/docs/en/mcp) | FULL | MCP and project workspace trust |
| S16 | Anthropic, [Claude Code permissions](https://code.claude.com/docs/en/permissions) | FULL | Permission model |
| S17 | Anthropic, [Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview) | FULL | Python/TypeScript, tools, permissions and authentication restrictions |
| S18 | MCP project, [2026-07-28 specification release](https://blog.modelcontextprotocol.io/posts/2026-07-28/) | FULL (release summary) | Protocol evolution, stateless core, authorization, deprecations |
| S19 | OpenAI, [ChatGPT and API billing](https://help.openai.com/en/articles/9039756-managing-billing-for-chatgpt-and-the-api-platform) | FULL; re-opened 2026-12-14 | Separate billing |

## Blender extended evidence — 2026-12-14
All entries below are INDEX, even when detailed code was returned. Repeated direct retrieval failed for key pages; no live source checkout or package download was made.
| ID | Official source | Evidence scope |
|---|---|---|
| S20 | [Upstream releases](https://projects.blender.org/lab/blender_mcp/releases) | Latest indexed v1.0.3, 2026-09-11; previous SDK fix; release assets |
| S21 | [MCP bundle manifest on main](https://projects.blender.org/lab/blender_mcp/src/branch/main/mcp/manifest.json) | Package 1.0.2, schema 0.4, Python >=3.10, GPL |
| S22 | [Python package metadata on main](https://projects.blender.org/lab/blender_mcp/src/branch/main/mcp/pyproject.toml?display=source) | Version 1.0.2, SDK constraint >=1.2.0,<2, dependencies |
| S23 | [Blender add-on manifest on main](https://projects.blender.org/lab/blender_mcp/src/branch/main/addon/blender_mcp_addon/blender_manifest.toml) | Add-on 1.0.0, Blender >=5.1, network permission, GPL |
| S24 | [Pinned upstream tool list](https://projects.blender.org/lab/blender_mcp/src/commit/dbbf836ad4b1025f14a2b3b504c43903f39e0b04/readme_tools.rst) | Tool inventory, interactive/background code, scene inspection, render and documentation |
| S25 | [TCP server source on main](https://projects.blender.org/lab/blender_mcp/src/branch/main/addon/blender_mcp_addon/mcp_to_blender_server.py) | Localhost default, request processing and code execution; no authentication proof |
| S26 | [Upstream commit graph](https://projects.blender.org/lab/blender_mcp/graph) | v1.0.3 tag metadata, subsequent license and manual changes |
| S27 | [Local LLM guide](https://projects.blender.org/lab/blender_mcp/src/branch/main/readme_local_llm.rst) | HTTP transport option, online-access prerequisite, local workflow |
| S28 | [Pinned earlier upstream README](https://projects.blender.org/lab/blender_mcp/src/commit/98dfe83db6e860ee4295ed1e3a9fa77b937acff1) | Explicit warning and VM recommendation |
| S29 | [Weak sandbox source on main](https://projects.blender.org/lab/blender_mcp/src/branch/main/addon/blender_mcp_addon/weak_sandbox.py) | Explicit non-sandbox design and limited protections |
| S30 | [Blender Lab Q1 2026 activity report](https://www.blender.org/development/blender-lab-activity-report-q1-2026/) | Artist-assistive MCP exploration |
| S31 | [Upstream wiki](https://projects.blender.org/lab/blender_mcp/wiki) | Official documentation and proof-of-concept linkage |

S04–S09 were revisited through official indexed content. The richer excerpts corroborate requirements, project structure, security warnings and AI policy, but direct full-text retrieval remains blocked. S20–S26 expose differing indexed release/manifest versions; do not assume same snapshot or package defect. Verify exact release artifacts before test authorization.

## Evidence limitations
Full Blender Lab and Foundation pages were inaccessible through the research interface; indexed official excerpts support limited findings only. No source was independently archived, no exact installed component versions were observed, and no accounts, tools or runtime environments were connected. The MCP release summary is not a full conformance audit. Verify actual protocol versions supported by each client/server rather than assuming all implement the July 2026 revision. Recheck terms, commercial eligibility and source freshness at the next gate.

## Audit additions — 2026-12-14
| ID | Official source | Access | Evidence scope |
|---|---|---|---|
| S32 | [ChatGPT Learn MCP](https://learn.chatgpt.com/docs/extend/mcp) | FULL | Desktop STDIO/Streamable HTTP, shared Codex config, Web/Work distinction |
| S33 | [Plugins in ChatGPT](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt) | FULL | Local plugin execution on Desktop and account/surface boundaries |
| S34 | [Desktop-only plugins](https://developers.openai.com/plugins/deploy/desktop-only) | FULL | Local plugin public submission restrictions; different from local configuration |
| S35 | [GitHub available rules for rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets) | FULL | Public repository eligibility, review, force push, deletion, bypass |
| S36 | [GitHub about protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches) | FULL | Classic branch protection and admin bypass |
| S37 | [GitHub about rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets) | INDEX | Ruleset scope, layering and eligibility |

S03, S11, S14 and S19 upgraded to FULL after direct retrieval. The original 13 non-Blender pages were re-opened in this remediation; S18 is the release summary, not the whole specification. S04, S20, S21, S29 direct retries remain blocked. Other Blender entries retain historical INDEX evidence. See [dated source evidence notes](SOURCE_EVIDENCE_SNAPSHOTS.md) for scope and immutable archive gap. These notes are not original-page archives or source hashes. 37 registered source entries; no runtime qualification.

## Desktop MCP research additions — 2026-12-14
| ID | Official source | Access | Evidence scope |
|---|---|---|---|
| S38 | [ChatGPT Learn configuration reference](https://learn.chatgpt.com/docs/config-file/config-reference) | FULL | Executor identity, tool allow/deny and approval modes, startup/timeout, credentials |
| S39 | [Moving to the new ChatGPT desktop app](https://help.openai.com/en/articles/20001276-moving-to-the-new-chatgpt-desktop-app) | FULL | Windows/macOS new app, Classic distinction, modes and history |
| S40 | [Blender Lab upstream README](https://projects.blender.org/lab/blender_mcp/src/branch/main/readme.md?display=source) | INDEX; direct retrieval failed | STDIO process and local TCP add-on bridge |
| S41 | [Epic PCG and LLMs using Unreal MCP](https://dev.epicgames.com/documentation/unreal-engine/working-with-pcg-and-llms-using-unreal-mcp-in-unreal-engine?lang=en-US) | FULL | Experimental PCG workflow; default activation differs from S01 |
| S42 | [Importing and syncing plugin marketplaces from GitHub](https://help.openai.com/en/articles/20001504-importing-and-syncing-plugin-marketplaces-from-github) | FULL | Desktop-only label and separate role/auth conditions |

S01,S10,S32,S33 re-opened; S04 direct retry blocked, S40 indexed only. 42 registered entries, not 42 independently archived sources. See [Desktop report](CHATGPT_DESKTOP_MCP_RESEARCH.md) and [dated evidence](SOURCE_EVIDENCE_SNAPSHOTS.md). No runtime or package proof.

## Coordination architecture source review — 2026-12-14
| ID | Official source | Access | Evidence scope |
|---|---|---|---|
| S43 | [Codex App Server](https://learn.chatgpt.com/docs/app-server) | FULL | Rich client/session/events and approvals protocol; distinct from MCP; prefer SDK for automated jobs |
| S44 | [Run Claude Code programmatically](https://code.claude.com/docs/en/headless) | FULL | CLI/Agent SDK noninteractive interfaces and structured output; permission review required |
| S45 | [Developer settings](https://learn.chatgpt.com/docs/developer-settings?surface=app) | FULL | Same-project Desktop/IDE context; shared Codex config; managed Work distinction |
| S46 | [Codex MCP server removal](https://learn.chatgpt.com/docs/mcp-server) | INDEX | Removed server, app-server not an MCP drop-in |

S13 and S17 re-opened; S01 official indexed content reconfirmed experimental/local unauthenticated editor boundary. S43–S46 extend source register to 46 entries. These are source links and paraphrased research notes, not immutable archives or runtime proof. No new Blender full-source review. See [client coordination](../architecture/CLIENT_COORDINATION_ARCHITECTURE.md).

## Repository-only scope (v0.3.0)
All S01–S46 entries, access classifications and prior research dates retained unchanged. SDK, app-server and API sources are historical/vendor reference evidence, not ACC implementation choices. No external sources re-fetched or access statuses upgraded in this documentation-only correction.

## Agent Skills research — 2026-12-14
| ID | Official source | Access | Evidence scope |
|---|---|---|---|
| S47 | [Agent Skills specification](https://agentskills.io/specification) | FULL | Required YAML, folder and name constraints, optional fields |
| S48 | [OpenAI Build skills](https://learn.chatgpt.com/docs/build-skills) | FULL | Codex and Desktop use, .agents/skills, explicit invocation, CLI description changes |
| S49 | [Skills in ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) | FULL | Eligible workspace plans, upload, permissions, scanning |
| S50 | [Claude Code skills](https://code.claude.com/docs/en/skills) | FULL | .claude/skills discovery, invocation, scope, sync and collisions |
| S51 | [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude) | FULL | Custom upload, code execution prerequisite and eligibility |
| S52 | [Create custom skills in Claude](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills) | INDEX | ZIP folder packaging and testing guidance |

52 source entries. S47–S51 full pages retrieved; S52 retrieved through official indexed content, not independently opened in full. No archive or runtime proof. Existing S01–S46 evidence preserved. See [compatibility research](AGENT_SKILLS_COMPATIBILITY.md).
