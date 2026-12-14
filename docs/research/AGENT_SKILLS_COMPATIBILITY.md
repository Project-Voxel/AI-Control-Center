# Agent Skills standard and client compatibility

**Date:** 2026-12-14 | **Library:** 1.0.0 | **Evidence:** official documentation, not local testing.
See [source register](SOURCE_REGISTER.md), S47–S52. This research supports instruction-only portability, not guaranteed interoperability or account entitlement.

## Standard
Agent Skills defines a named folder with SKILL.md, YAML frontmatter and Markdown instructions. Required name is 1–64 lowercase letters/digits/hyphens, no leading/trailing or repeated hyphens, matching its directory. Required description is nonempty, at most 1024 characters, and describes task fit. Optional metadata is a string-to-string map; compatibility, license and experimental allowed-tools are optional. Supporting scripts/references/assets are not required. Progressive disclosure means clients may load metadata first and full instructions on selection. Actual discovery behavior varies. See S47.

## Surface matrix
| Surface | Official documented route | Project decision / limitation |
|---|---|---|
| Codex CLI / IDE | Repo or user .agents/skills; explicit $ mention or /skills [S48] | Copy reviewed selected folders manually; canonical skills/ is not an auto-discovery location. Name collisions possible. CLI 0.176.0+ default initial list may omit descriptions. |
| ChatGPT Desktop | Standalone skills on supported desktop surfaces; @ selection [S48] | Verify build, account and execution mode; no assumption of all Chat/Work/Codex sessions sharing configuration. |
| ChatGPT Web / workspace | Eligible workspace skills upload/create/share [S49] | Help Center lists Business, Enterprise, Healthcare and Edu eligibility. If feature absent, use file reference/paste. No entitlement inferred; no plugin distribution planned. |
| Claude Code | Project or personal .claude/skills, /skill-name [S50] | Copy reviewed folders manually; scope, collisions, trust and account-sync rules differ. Local personal folders not automatically visible in cloud sessions. |
| Claude chat / Cowork | Custom skill ZIP upload with code execution enabled, account/workspace controls [S51,S52] | Use supported UI only when approved. Package folder as root. No ZIP/import performed. |
| Manual reference | Existing AI client reads approved Markdown as task context | Universal fallback where file/paste supported; not native activation or a guarantee of tool access. |
| Gemini | Excluded | Not researched as a target; no route, fallback or installation. |

## Design decisions
One canonical skills/ library to avoid drift between client-specific directories. Use minimal common YAML fields and optional string metadata version/project. No allowed-tools, dynamic shell injection, agent-specific hooks, SDK wrappers, scripts, installers, external dependency declarations or plugin manifests. No license selected; omit optional license field. Each skill is independently readable without linked supporting files when uploaded alone. The shared policy is repeated in each skill so standalone copies retain project safeguards; actual task context must still be provided. Explicit selection is preferred; descriptions include positive and negative boundaries. Original 15 project requirements and existing risk/test gates unchanged.

## Research limitations
Official pages S47–S52 were opened or retrieved in the web research interface on the date above. These are paraphrased documentation observations, not immutable source archives. No official validator binary or vendor client executed, no accounts or settings inspected, no import, discovery, automatic selection, tool access or behavioral test performed. Verify actual client versions and plan/workspace policy before use. Native skill support does not grant GitHub, SSD, editor or MCP access. See [usage](../../skills/USAGE.md) and [test plan](../testing/SKILLS_VALIDATION_PLAN.md).
