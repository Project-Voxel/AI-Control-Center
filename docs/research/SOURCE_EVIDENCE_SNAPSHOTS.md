# Source Evidence Snapshots — Documentary Research

**Revision:** 1.0 | **Date:** 2026-12-14 | **Concept baseline:** v0.2.3

Documentation and planning only. No software or security settings changed. Proposed responsibilities and controls require team approval.

## Evidence method
These are dated, version-aware **paraphrased research notes**, not full webpage archives, publisher signatures, independently captured raw content, or package hashes. They preserve what was observed and what was not verified. Avoid republishing complete copyrighted pages. Future authorized archival should record source URL, retrieval time, version/commit, content fingerprint of lawfully retained artifact, access method and evidence location. No such fingerprint is asserted for these notes. Use [source register](SOURCE_REGISTER.md) for URLs. Date of recheck: 2026-12-14.

| Source ID | Access observed | Locator / version | Evidence summary |
|---|---|---|---|
| S01 | FULL, re-opened | UE 5.9, introduction and How the Server Runs | Entire feature experimental; local editor server lacks auth, local processes may call tools; game-thread serialization |
| S02 | FULL, re-opened | UE 5.9 release notes | New AI/editor facilities and experimental toolsets; not proof for every UE5 release |
| S03 | FULL, upgraded | Python with AI Agents, prerequisites and script tools | Editor Python requires plugin; execute capability can inspect/change project; not read-only |
| S04 | INDEX historical, direct retry failed | Lab project warning | Unrestricted code/data risk; no safety claim |
| S05–S09 | INDEX from preceding audit | Lab listing, upstream project, Foundation May and June policy | Released designation; separate add-on; dated AI policy; full retrieval remains unverified |
| S10 | FULL, re-opened | Can I connect to a local MCP server? | Custom remote MCP connection and secure tunnel route; not the Desktop local executor route |
| S11 | FULL, upgraded | MCP servers API guide, introduction | Remote tools or Secure MCP Tunnel, approvals supported |
| S12 | FULL, re-opened | MCP guide, Desktop configuration and Web use | Desktop/CLI/IDE share config; Web does not read local Codex config |
| S13 | FULL, re-opened | Codex SDK overview | Programmatic agent control; SDK is a candidate, not an installed dependency |
| S14 | FULL, upgraded | Claude Platform features overview | API features and tool infrastructure; no local editor proof |
| S15 | FULL, re-opened | Claude Code MCP installation/permissions sections | Local stdio and remote MCP options; workspace trust |
| S16 | FULL, re-opened | Claude Code permissions | Permission settings require review; external server safety remains independent |
| S17 | FULL, re-opened | Agent SDK overview | Programmatic agent, tools and approval flow; verify current authentication terms before adoption |
| S18 | FULL, re-opened | MCP specification release summary, 2026-07-28 | Protocol evolution and authorization; not a conformance test or complete specification |
| S19 | FULL, upgraded | Billing overview | ChatGPT subscription and API billing are separate |
| S20,S21 | INDEX re-observed, direct retry failed | Upstream release listing and main manifest | Indexed release evidence and manifest context; exact tag/payload not checked |
| S22–S28,S30,S31 | INDEX historical | Prior Blender research, manifests and pinned links | Retain previous version/architecture findings as limited; not freshly fully fetched |
| S29 | INDEX historical; direct retry failed | weak_sandbox.py; related indexed upstream commit | No reliable security boundary; no exhaustive source audit |
| S32 | FULL | ChatGPT Learn MCP, Desktop and Work Cloud sections | Desktop supports STDIO/Streamable HTTP; local execution differs from cloud; hook limitations |
| S33 | FULL | OpenAI Help Center, Plugins in ChatGPT, local apps | Local MCP apps can run on Desktop; saving to account does not make them usable on web/mobile; eligibility varies |
| S34 | FULL | Desktop-only plugin submission | Local plugin distribution differs from personal MCP configuration; public submissions restricted to approved partners |
| S35 | FULL | GitHub available rules for rulesets | Public repository eligibility, PR review, no force push, deletion and bypass options |
| S36 | FULL | GitHub about protected branches | Classic protection alternative and admin bypass considerations |
| S37 | INDEX | GitHub about rulesets | Layering, roles and eligibility; implementation not authorized |

## Reproducibility gap
31 previous source entries retained; six additional references S32–S37 recorded. Four formerly INDEX non-Blender entries upgraded following direct retrieval (S03,S11,S14,S19). All 13 original non-Blender pages were opened in this remediation, with S18 specifically a release summary. The earlier audit attempted all 18 Blender links; this remediation re-attempted four key Blender URLs (S04,S20,S21,S29) without direct success. Other Blender evidence is historical and labeled accordingly. No original page contents or release packages archived. Full-source review and exact release verification remain BLOCKED. Source freshness must be revisited at selection and qualification. AUD-010 documentation updated; immutable source archival remains OPEN.

## Desktop follow-up evidence notes — 2026-12-14
| Source | Access | Locator / paraphrased finding |
|---|---|---|
| S01 | FULL, re-opened | Tool Search, How the Server Runs, Configuration Reference, Limitations: default meta-tool dispatcher, local HTTP/SSE, no auth, instance metadata, serial calls |
| S32 | FULL, re-opened | Connect existing MCP, Desktop configuration, Web, other options: shared host configuration, local executor, scoped tools, Work Cloud limitations |
| S33,S10 | FULL, re-opened | Local plugins vs remote custom MCP route; authorization and surface restrictions |
| S38 | FULL | Configuration reference MCP fields: executor, allow/deny, per-tool approval, timeout, auth fallback |
| S39 | FULL | Moving to new app: new Desktop vs Classic, Windows/macOS, distinct modes |
| S40,S04 | INDEX; direct retries failed | README STDIO/TCP architecture and Lab isolation warning; not full review |
| S41 | FULL | PCG prerequisites: plugin/server default statements differ from S01; actual version/settings inspection needed |
| S42 | FULL | Desktop-only marketplace label and underlying authorization requirements |

These are paraphrased notes, not immutable source archives. No exact installation, account, version or release verified. No software or package downloaded or executed.

## Repository-only scope (v0.3.0)
Preserve dated paraphrased vendor evidence, including SDK/app-server references, only as research. No ACC application or SDK wrapper planned. No new source snapshots or access verification in this revision.
