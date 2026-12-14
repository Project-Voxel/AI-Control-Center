# Repository Coordination Qualification Plan

**Revision:** 1.0-draft | **Date:** 2026-12-14 | **Concept:** v0.2.3 | **State:** DESIGNED / approval OPEN / NOT IMPLEMENTED / NOT TESTED

Design only. No configuration, code, infrastructure, provider connection or security setting changes authorized. Gemini excluded. Starting checkpoint: 0630bd8d863c1b25d58434780b00c46d446b77c878a6d6b9137cf6d66fe4d2fb.

## Purpose
Proposed human-workflow and existing-tool refinements of existing AI-T, RT-T, B-T and D-T cases; not replacement or new top-level requirements. All cases NOT TESTED; documentary Blender prerequisite BLOCKED. No installation or tests authorized.
| ID | Requirement links | Parent cases | Acceptance evidence |
|---|---|---|---|
| A-T01 | R-01,R-04,R-15 | AI-T01–03,RT-T01 | Exact supported Unreal version, qualified restricted inspection |
| A-T02 | R-02,R-07,R-13 | RT-T02,AI-T16,T18 | Two individual identities, private scope, denial of cross-project access |
| A-T03 | R-03,R-09,R-13 | AI-T11,D-T04,RT-T07 | Approved provider identity, unknown/Gemini routes denied |
| A-T04 | R-07,R-09,R-10 | RT-T03,D-T01–03 | Manual task bundle handoff, scoped output and human review; no chat-history access |
| A-T05 | R-09,R-10,R-15 | AI-T06,T07,RT-T07 | Authorized existing Codex/Claude session, human-reviewed result record; no custom SDK wrapper or undocumented UI control |
| A-T06 | R-04,R-10,R-13 | AI-T05,D-T07,D-T09 | Effective local operation boundary, denial and reversible approved mutation |
| A-T07 | R-05,R-11,R-13 | AI-T13–15,B-T01–16 | Full source and isolation gates before Blender execution; reviewed asset round trip |
| A-T08 | R-06,R-08,R-11 | RT-T04,T05,AI-T16 | Two roots, authoritative lock/revision, stale/conflicting changes safely blocked |
| A-T09 | R-08,R-10,R-13 | RT-T06 | Approved repository controls and reviewed publish, no bypass |
| A-T10 | R-12,R-14 | RT-T04,T05,AI-T17 | Independent restore of metadata and assets against manifest, agreed recovery targets |
| A-T11 | R-10,R-14 | AI-T17,D-T10 | Cancel/timeout/unknown mutation reconciliation; no replay, preserved evidence |
| A-T12 | R-07,R-10,R-13 | AI-T12,T18,D-T12 | Approval expiry/revocation, prompt injection containment, sanitized evidence |
| A-T13 | R-02,R-07,R-14 | AI-T16,T17,RT-T02 | Offline drafts only; duplicate events/stale revision rejected; reconcile |
| A-T14 | R-11,R-15 | RT-T08,B-T15 | Reproducible asset provenance with approved export/import settings |
| A-T15 | R-09,R-14,R-15 | RT-T07,AI-T10 | Existing client version drift or unknown availability identified; unsupported work stopped |
| A-T16 | R-01–R-15 | Existing traceability matrix | Independent team review of applicable evidence and routine collaboration approval; no ACC software release |

## Evidence discipline
Record case ID, parent cases, approved actor, scope, baseline ref, exact client/engine/SDK versions, sanitized input, expected/actual output, state diffs, permission/lock/route observations, outcome, recovery and reviewer. Do not count a design review as an execution PASS. No gate currently passed. All numerical acceptance thresholds (performance, recovery, cost) require approval. B-G0 remains BLOCKED; A-T07 execution HOLD. See [traceability matrix](../requirements/REQUIREMENTS_TRACEABILITY_MATRIX.md), [system architecture](../architecture/SYSTEM_ARCHITECTURE.md), [decisions](../architecture/ARCHITECTURE_DECISIONS.md).

## Repository-only scope (v0.3.0)
A-T01–A-T16 identifiers retained; scenarios qualify procedures and existing tools only. No tests executed. ACC is a GitHub repository, not a software application.
