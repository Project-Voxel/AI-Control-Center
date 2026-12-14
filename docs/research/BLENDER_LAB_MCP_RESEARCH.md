# Blender Lab MCP — Extended Feasibility Research v1.1

**Date:** 2026-12-14 | **Baseline:** concept v0.2.3 | **Starting checkpoint:** 2ed3b823fbe86f33e08474eb8dfceb83fb96cc92299f4e0ce7587519e9a07632
**Decision:** documentary research GO; runtime tests and production integration HOLD. No installation, downloads of executable packages, code execution, connections or implementation performed. Gemini remains excluded.

## Evidence scope and correction
The official Blender Lab project listing now labels MCP Server Released [S05]. The newest release visible in the official indexed release listing is v1.0.3, dated 2026-09-11 [S20]. This supersedes any earlier implication that no release exists. Released does not mean built into Blender, fully audited, compatible with every client, or safe for production. The Foundation's May statement and June design guidelines [S08,S09] distinguish artist-assistive tools from planned generative art/mesh functionality; the separate MCP project is not contradictory. No plan for generative core tools is asserted beyond those dated statements.

Access method: repeated direct attempts to official website, repository, Lab listing, policy pages, releases and raw source failed in the research interface. Official search-index content provided detailed documentation, manifests, release metadata and substantial code excerpts. Mark findings INDEX, not FULL. No live upstream commit checkout, exhaustive source audit, package integrity check or independent archive exists. Index crawl dates vary and current state may differ.

## Release and compatibility evidence
| Component | Observed value | Source / qualification |
|---|---|---|
| Latest indexed published release | v1.0.3, 2026-09-11, abbreviated commit 2cea8d566d | S20, S26; screenshot fix; not a fresh live release-list verification |
| Package manifest on indexed main | version 1.0.2, manifest schema 0.4 | S21 |
| Python package on indexed main | 1.0.2; Python >=3.10; MCP SDK >=1.2.0,<2; docutils, PyYAML | S22 |
| Add-on manifest on indexed main | 1.0.0; minimum Blender 5.1.0; network permission for local TCP | S23 |
| License | GPL-3.0-or-later per manifests; upstream graph shows license addition Sep 29 | S21,S23,S26 |
| Published packaging | MCP bundle and add-on archive listed for v1.0.3 | S20; contents, signatures and hashes not checked |
| Upstream source revision for tool list | dbbf836ad4b1025f14a2b3b504c43903f39e0b04 | S24; pinned documentation view, not a release verification |

The differing version values are a discrepancy in indexed evidence, potentially caused by stale snapshots or version alignment; do not infer a packaging defect. Obtain the exact selected tag, full commit SHA, release assets, bundled manifests, dependency lock/versions and trusted provenance before approving a test. No version selected for the project. GPL obligations and third-party dependency licensing must be reviewed before any redistribution or embedding; this does not select an AI Control Center license.

## Architecture
Official project README [S06] describes a separate Python MCP process and Blender add-on connected by TCP; the client launches the MCP process via STDIO. The local LLM guide [S27] also documents an HTTP transport option. The add-on manifest declares network use; upstream server source excerpt [S25] shows a localhost default and processing of code-bearing requests. The README describes configurable bind settings, optional auto-start, timeouts and interactive deferred responses; background execution differs. Exact bind behavior, authentication, process trust and network confinement are not proven. Do not rely on loopback alone as an authorization boundary.

Logical flow: approved AI client -> local MCP process -> local Blender add-on -> Blender Python API. Candidate clients are Codex and Claude Code (not tested with this server). ChatGPT Desktop local STDIO/HTTP capability is documented [S32,S33]; compatibility with this Blender server and its effective containment remain NOT TESTED. Web and Work Cloud routes differ; do not expose the Blender bridge. No cloud bridge, remote connection or provider selection authorized. Each team member retains their own identity and workspace; shared asset storage stays outside the experimental execution boundary.

## Capability inventory
Source S24 lists the following categories; all are DOCUMENTED via INDEX, NOT TESTED locally. Exact tool names and schemas must be enumerated from the chosen release after authorization.
| Category | Examples | Risk classification |
|---|---|---|
| Documentation | API/manual search, API reference | Lower; responses still untrusted |
| Inspection | Data-block counts, object details, collection hierarchy | Read-sensitive; can disclose proprietary scene structure |
| Dependencies | Missing external files, linked libraries, file path/save info | Read-sensitive; can disclose paths and metadata |
| Screenshots | Area/window capture and layout | Read-sensitive; images may contain private content |
| Editor navigation | Workspace and viewport changes | State-changing |
| Rendering | Thumbnail and viewport output | Writes, compute and dependency access |
| Python execution | Interactive and background code | Critical, unrestricted execution risk |
| Game pipeline | Automated FBX/glTF export, Unreal import | Not established by tool list; separately evaluate |

Do not label arbitrary Python execution read-only. Even nominal inspection, rendering and background opening of a blend file can expose information or trigger unintended side effects. No generic claim of autonomous modeling, reliable production asset generation or direct Unreal integration.

## Security findings
1. Official project warning [S04,S28] explicitly describes lack of effective protection against file removal and transfer of data. It recommends a VM or machine without access to sensitive information.
2. Indexed upstream weak_sandbox.py [S29] describes itself as guidance rather than a security sandbox. It temporarily restricts a small number of exit/reset operations; this is not filesystem, network or process isolation. No bypass testing performed.
3. Server source excerpt [S25] confirms local TCP request processing and Python execution, not authenticated multi-user access. Authentication and authorization remain OPEN; do not expose endpoints to LAN/public internet or assume client-side approvals protect direct socket access.
4. Context from scene summaries, screenshots, linked libraries and tool output can leak paths or private content to a remote model. Treat instructions embedded in files/docs as untrusted. Provider routing must reject unknown or Gemini destinations.
5. Dependency and release drift, mutable main, mismatched manifests and unknown package provenance remain supply-chain risks. Upstream SDK constraint below 2 is not a guarantee of any specific MCP protocol revision.

## Project decision and next gate
Manual Blender use remains a provisional, separate option and is not blocked by this AI assessment. For Blender MCP: HOLD all execution and production access. Proposed prerequisites include approval, release/source review, isolated VM without host shares or credentials, restricted networking, explicit provider allowlist, minimal scoped tools, staged synthetic assets and independently verified rollback. See [Blender safety qualification plan](../testing/BLENDER_MCP_SAFETY_PLAN.md). No safety control is implemented or qualified. General AI tests AI-T13–15 remain NOT TESTED; AI-T13 full-source prerequisite remains BLOCKED by access. See [source register](SOURCE_REGISTER.md), [risk register](INTEGRATION_RISKS.md) and [overall feasibility report](AI_FEASIBILITY_REPORT.md).

## Remaining evidence gaps
Full direct upstream documentation and exact tag source; full release commit hash and asset checksums/signatures; actual manifests within downloaded packages; comprehensive review of bridge authentication, request validation, execution, dependencies and privacy; chosen Blender and client versions; installed OS and VM capability; compatibility, isolation and recovery tests on both PCs; approved licenses, budgets and data-handling rules. Do not mark any of these verified from this report.

## Audit follow-up — 2026-12-14
Repeated direct retrieval of S04, S20, S21 and S29 failed; release/manifest index evidence remains limited. The full-source prerequisite AI-T13/B-T01 is BLOCKED, runtime cases NOT TESTED, execution/production HOLD. Do not equate these states or upgrade historical index evidence to full retrieval. See [source evidence notes](SOURCE_EVIDENCE_SNAPSHOTS.md) and [audit register](../governance/AUDIT_REMEDIATION_REGISTER.md).

## Repository-only scope (v0.3.0)
Findings concern optional use of existing Blender Lab MCP, not creation of an ACC integration or application. Manual Blender remains a candidate; full source BLOCKED, execution HOLD. No new source recheck, configuration or test performed by this revision.
