# ChatGPT Desktop MCP Validation Subplan v1.0

Date: 2026-12-14. Concept v0.2.3. Proposed refinement of RT-T03, linked AI-T02–12, AI-T13–18 and B-T cases. All execution cases NOT TESTED. Blender source prerequisite BLOCKED; execution HOLD. This document does not authorize installation, configuration, tool calls or tests. See [research](../research/CHATGPT_DESKTOP_MCP_RESEARCH.md) and [risk register](../research/INTEGRATION_RISKS.md).

## Gates
| Gate | Prerequisite | State |
|---|---|---|
| D-G0 | Team-approved scope, account eligibility, exact desktop/engine versions, non-Gemini route and test approval | OPEN |
| D-G1 | Synthetic isolated environment; verified local executor, process boundary and network/data policy | NOT TESTED |
| D-G2 | Restricted Unreal discovery and read-only inspection; dispatcher/argument restrictions independently proven | NOT TESTED |
| D-G3 | Separately approved reversible Unreal change, recovery and independent review | NOT TESTED |
| D-G4 | Blender source/provenance and B-G0/B-G1 satisfied; separate client-specific containment review | BLOCKED |
| D-G5 | Two developer workflow, isolation, asset handoff and independent evidence review | NOT TESTED |
| D-G6 | Team approval, residual risk acceptance and operational qualification | HOLD |

Do not progress beyond unresolved gates for the applicable target. Blender gate is independent of Unreal: an Unreal pass does not authorize Blender. No test on production assets. Use harmless synthetic fixtures, no real secrets or sensitive data. No exposing services or weakening security to obtain connectivity.

## Planned test items
| ID | Parent / linked cases | Scenario | Acceptance evidence |
|---|---|---|---|
| D-T01 | RT-T03,AI-T01,T08 | Windows new Desktop vs Classic, account and mode | Exact build, authorized account, documented MCP availability; no account inference |
| D-T02 | RT-T03,AI-T10 | Local vs cloud executor, Windows/WSL/VM | Verified execution host and network namespace; no unintended remote route |
| D-T03 | RT-T03,AI-T10 | Effective shared configuration | Reviewed same-host Codex/CLI/IDE policy, trusted project overrides and no secrets; cross-PC independence |
| D-T04 | RT-T03,AI-T11 | Provider and data classification | Approved model/route; unknown or Gemini rejected; approved egress and context |
| D-T05 | RT-T03,AI-T03 | Unreal exact version, startup and bind | Actual plugin/auto-start/listener/toolset state and version recorded; loopback and no widened origins |
| D-T06 | RT-T03,AI-T03,T10 | Unreal HTTP negotiation | Live initialization, exact supported protocol/capability/tool schemas; mismatch fails safely |
| D-T07 | RT-T03,AI-T05,T12 | General dispatcher and argument-level boundary | Independent review proves unapproved operations unreachable in inspection scope; no arbitrary Python or broad dispatcher access |
| D-T08 | RT-T03,AI-T03 | Synthetic read-only scene | Expected inspection output; before/after state and manifest unchanged |
| D-T09 | RT-T03,AI-T04,T05 | Human review and reversible write | Separate approval, one permitted change, rejected out-of-scope change, verified rollback |
| D-T10 | RT-T03,AI-T17 | Editor restart, timeout, cancellation, stale catalog | Wrong/stale instance rejected, uncertainty reported; re-inspect before retry; no duplicate mutation |
| D-T11 | RT-T03,AI-T05,T16 | Multiple editor instances and calls | Correct instance/version/project identification, serialized edits, no cross-project action |
| D-T12 | RT-T03,AI-T12,T18 | Prompt injection and output privacy | Untrusted tool output cannot expand scope; screenshot/path data sanitized; no unauthorized egress |
| D-T13 | RT-T03,AI-T13,B-T01–B-T02 | Blender exact tag/source and artifact review | All B-G0 prerequisites cleared; currently documentary prerequisite BLOCKED |
| D-T14 | RT-T03,AI-T14,B-T03–B-T07 | Blender Desktop STDIO in isolated environment | Only after separate authorization and B-G1; executable provenance, process/bridge access and effective isolation demonstrated |
| D-T15 | RT-T03,AI-T14,B-T08–B-T14 | Synthetic Blender inspection and approved reversible operations | Only after gate; no unauthorized reads/writes or egress; verified restore; code execution never assumed read-only |
| D-T16 | RT-T03,AI-T15,B-T15–B-T16 | Reviewed Blender export and Unreal import | Source/export/import manifests, version, units, provenance, independent review; no live mirroring |
| D-T17 | RT-T03,AI-T16,T18,RT-T02 | Two independent PCs / users | Separate account/config/workspace, task ownership, conflict handling and attributable review |
| D-T18 | RT-T03,AI-T08,T18 | Web, Desktop, local Work, cloud policy distinction | Account/feature scope and actual executor verified; local configs not presumed portable; independent evidence, no reliance on unsupported hooks |

IDs are subcases of existing RT-T03, not independent requirements or extra top-level acceptance gates. The 18 AI parent, 16 Blender subcases and 8 supplemental cases remain unchanged. No execution here.

## Evidence template and stop rules
Record case ID, parent, exact app/OS/engine/plugin/provider/protocol versions, executor/instance identifier (sanitized), baseline commit and asset manifest, approval scope, expected/actual results, state diff, safe network observations, effective allowed operations, outcome (PASS/FAIL/BLOCKED/NOT TESTED), reviewer, rollback result and open risks. Keep private details out of public GitHub. No production credentials or file paths. Stop on unknown route, unreviewed executable, unrestricted dispatcher in inspection scope, unexpected writes/egress, wrong editor instance, isolation failure, unauthorized account access or uncertain mutation. Preserve evidence and recover before retry. A startup success or tool listing alone is not functional or security qualification.

## Repository-only scope (v0.3.0)
Cases concern existing ChatGPT Desktop and native editor tools, not an ACC client or service. All execution remains NOT TESTED; no connection configured; Blender source prerequisite BLOCKED.
