# AI-Control-Center

[Project-Voxel](https://github.com/Project-Voxel) · [Community](https://github.com/Project-Voxel/.github) · [Game hub](https://github.com/Project-Voxel/Voxel-Game)

## Snel starten met Project-Voxel

| Ik wil… | Open | Resultaat |
| --- | --- | --- |
| Een opdracht geven | [Opdracht](OPDRACHT.md) · [Startprompt](prompts/README.md) | Eén afgebakende taak met acceptatiecriteria |
| Werk hervatten | [Overdracht](OVERDRACHT.md) · [Invulblad](handoffs/README.md) | Laatste controle, blokkade en vervolgstap |
| Een onderhoudsronde doen | [Onderhoud](ONDERHOUD.md) | Wijzigingen en aandachtspunten met bewijs |
| Een specialist kiezen | [16 vaardigheden](skills/README.md) · [Gebruik](skills/USAGE.md) | Instructies voor de gekozen taak |
| Gereedschap of opslag controleren | [Tools](TOOLS.md) · [Windows en SSD](WINDOWS-EN-SSD.md) | Duidelijke grenzen voor de uitvoering |
| Iets openbaar delen | [Veiligheid](VEILIGHEID.md) · [Meldprocedure](SECURITY.md) | Controle van rechten en gevoelige informatie |

**Voor teamleden** · Open de centrale projectdocumentatie met je eigen toegang en kies **AI-start**. Daar staan de actuele interne bronnen en de laatste overdracht. Houd ingevulde opdrachten, bewijs en werkpaden binnen de toegestane omgeving.

**Publieke bronnen** · [Organisatieprofiel](https://github.com/Project-Voxel/.github/tree/main/profile) · [Game en downloads](https://github.com/Project-Voxel/Voxel-Game/releases) · [Onderzoek](docs/research/) · [Werkafspraken](AGENTS.md)

## Coordination baseline

Use SHA-256 compatible Git on `main`. Keep public research in [docs](docs/) and reusable instructions in [skills](skills/). Review proposed changes with a human maintainer. Never include credentials, private development material or unpublished game details.

> Central coordination of AI-assisted game development for collaborative Unreal Engine 5+ projects.

**Concept version:** 0.3.0 | **Status:** Repository documentation and coordination | **Updated:** 2026-12-16

AI Control Center (ACC) is a central GitHub repository for human coordination of AI-assisted game development, not a standalone application. No custom dashboard, AI engine, router, SDK adapter, database, backend, installer or updater is planned. Humans coordinate through Markdown and approved existing GitHub features.

## Confirmed direction

- Unreal Engine 5 and later is the target game engine.
- Multiple human developers will collaborate.
- Google Gemini is excluded from the planned AI providers.
- Existing AI capabilities inside Unreal Engine should be used where suitable rather than duplicated.

## Provisional direction

- Blender for modeling, animation and asset production, including compatible AI tools if available.
- Local SSD workspaces on multiple development PCs; storage paths may differ.
- OpenAI/ChatGPT/Codex, Anthropic/Claude and optional local AI are candidate integrations, not approved implementation choices.
- GitHub for collaboration, documentation and source control; large binary asset storage and locking remain undecided.

## Documentation

- [Master concept](docs/concept/MASTER_CONCEPT.md)
- [Repository architecture](docs/architecture/REPOSITORY_STRUCTURE.md)
- [Project status](docs/PROJECT_STATUS.md)
- [Current work plan](docs/CURRENT_WORK_PLAN.md)
- [Agent instructions](AGENTS.md)

## Agent Skills library — v1.0.0

- [16 specialist skills](skills/README.md)
- [ChatGPT, Codex and Claude usage](skills/USAGE.md)
- [Official standards and compatibility](docs/research/AGENT_SKILLS_COMPATIBILITY.md)
- [Skill validation plan](docs/testing/SKILLS_VALIDATION_PLAN.md)

Instruction-only canonical Markdown. Native installation and behavioral qualification remain NOT TESTED; no Gemini or ACC software.

## Documentation foundation

- [Master project instructions](docs/MASTER_PROMPT.md)
- [Project requirements](docs/requirements/PROJECT_REQUIREMENTS.md) · [Scope](docs/requirements/PROJECT_SCOPE.md)
- [AI integration](docs/specifications/AI_INTEGRATION_SPEC.md) · [Collaboration](docs/specifications/COLLABORATION_SPEC.md)
- [Storage policy](docs/policies/STORAGE_POLICY.md) · [Synchronization](docs/specifications/SYNCHRONIZATION_SPEC.md) · [Asset pipeline](docs/specifications/ASSET_PIPELINE.md)
- [Roadmap](docs/ROADMAP.md) · [Security](SECURITY.md)
- [Contributing](CONTRIBUTING.md) · [Code of conduct](CODE_OF_CONDUCT.md) · [Support](SUPPORT.md)
- [Changelog](CHANGELOG.md) · [License decision (open)](docs/governance/LICENSE_DECISION.md)

## Technical feasibility research

- [AI feasibility report](docs/research/AI_FEASIBILITY_REPORT.md)
- [Blender Lab MCP extended research](docs/research/BLENDER_LAB_MCP_RESEARCH.md)
- [Blender MCP safety qualification plan](docs/testing/BLENDER_MCP_SAFETY_PLAN.md)
- [ChatGPT Desktop MCP research](docs/research/CHATGPT_DESKTOP_MCP_RESEARCH.md)
- [Desktop MCP validation subplan](docs/testing/CHATGPT_DESKTOP_MCP_VALIDATION_PLAN.md)
- [Official source register](docs/research/SOURCE_REGISTER.md)
- [Integration risks](docs/research/INTEGRATION_RISKS.md)
- [Planned validation cases](docs/testing/AI_INTEGRATION_VALIDATION_PLAN.md)

## Audit remediation and traceability

- [Requirements traceability matrix](docs/requirements/REQUIREMENTS_TRACEABILITY_MATRIX.md)
- [Audit remediation register](docs/governance/AUDIT_REMEDIATION_REGISTER.md)
- [Repository protection review](docs/governance/REPOSITORY_PROTECTION_REVIEW.md)
- [Dated source evidence notes](docs/research/SOURCE_EVIDENCE_SNAPSHOTS.md)

## Repository operating model and AI collaboration

- [Repository operating model](docs/architecture/SYSTEM_ARCHITECTURE.md)
- [Existing client coordination](docs/architecture/CLIENT_COORDINATION_ARCHITECTURE.md)
- [Task, prompt and evidence templates](docs/specifications/COORDINATION_CONTRACTS.md)
- [Existing tool security boundaries](docs/architecture/DEPLOYMENT_SECURITY_ARCHITECTURE.md)
- [Architecture decisions](docs/architecture/ARCHITECTURE_DECISIONS.md)
- [Coordination verification plan](docs/testing/ARCHITECTURE_VALIDATION_PLAN.md)

## Public repository boundary

This repository is public. Do not commit credentials, private conversations, personal data, proprietary game assets, private machine paths or confidential project information. The actual game and its data may use a separate restricted workspace, subject to team approval.

The former standalone application direction is superseded. No ACC software is planned. Actual game development belongs in an approved separate game workspace. No new integrations, workflows or settings changes are performed by this revision.
