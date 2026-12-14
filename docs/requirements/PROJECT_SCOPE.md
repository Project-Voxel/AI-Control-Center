# Project Scope

**Baseline:** concept v0.2.3 | **Document revision:** 1.0-draft | **Date:** 2026-12-14

Design and planning only. Proposed controls are not implemented or verified. Team approval is required before implementation.

## In scope for current phase
Requirements and architecture for team-oriented AI-assisted Unreal Engine game development; assessment of existing Unreal AI, possible Blender AI, external providers excluding Gemini, shared project context, collaboration, local SSD storage, controlled asset exchange, security and validation planning.

## Proposed MVP (not approved)
One shared project with two human developers; one approved AI integration; task and context registry; explicit read/write permissions; one safe editor workflow; one repeatable asset handoff; documented version control and recovery. The initial prototype may use manual steps where automation is not yet safe. No requirement to build a dashboard before proving integration value.

## Out of scope
Game genre, story, mechanics and production assets until separately agreed; runtime NPC AI unless separately approved; replacement of engine-native AI; unrestricted autonomous writes; cloud hosting, external services, paid provider plans, mobile clients, automatic deployments and software implementation during the current phase.

## Boundaries
AI Control Center coordinates development; the actual Unreal project retains its native layout. Whether game assets reside in a separate restricted repository is an open decision. Public documentation must exclude proprietary content. The center must not assume access to another developer's machine, account or local files.

## Decision and acceptance
Project owner and team must agree scope, chosen engine versions, provider access, storage topology, roles, costs and measurable acceptance criteria. Scope expansion requires a recorded rationale, impact, owner approval and updated requirements.
