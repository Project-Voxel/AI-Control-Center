# AI Control Center

> Central coordination of AI-assisted game development for collaborative Unreal Engine 5+ projects.

**Concept version:** 0.2.3 | **Status:** Design only | **Updated:** 2026-12-14

AI Control Center is intended to help a team of human developers coordinate AI tools, game development tasks, shared project knowledge and asset workflows.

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

## Public repository boundary

This repository is public. Do not commit credentials, private conversations, personal data, proprietary game assets, private machine paths or confidential project information. The actual game and its data may use a separate restricted workspace, subject to team approval.

No software, workflows, AI connections or Unreal/Blender plugins are implemented by this concept initialization.
