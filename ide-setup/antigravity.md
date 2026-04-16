# Antigravity Setup

Antigravity uses [Agent Skills](https://agentskills.io/home) — folders containing a `SKILL.md` file with instructions the agent follows for specific tasks.

## Where Skills Live

| Path | Scope |
|---|---|
| `<workspace-root>/.agents/skills/<skill-folder>/` | Workspace-specific |
| `~/.gemini/antigravity/skills/<skill-folder>/` | Global (all workspaces) |

## Setup

1. Create `.agents/skills/` in your project root
2. Create one folder per skill with a `SKILL.md` inside

```
.agents/skills/
├── flutter-architecture/
│   └── SKILL.md
├── flutter-bloc/
│   └── SKILL.md
├── flutter-cubit/
│   └── SKILL.md
├── flutter-repository/
│   └── SKILL.md
├── flutter-di/
│   └── SKILL.md
├── flutter-routing/
│   └── SKILL.md
├── flutter-localization/
│   └── SKILL.md
└── flutter-testing/
    └── SKILL.md
```

Each `SKILL.md` needs YAML frontmatter with a `description` field, followed by the skill content:

```markdown
---
name: flutter-architecture
description: Scaffolds Flutter feature modules following Clean Architecture with BLoC. Use when creating new features, setting up layer boundaries, or structuring a module end-to-end.
---

<!-- paste flutter-clean-architecture.md content here -->
```

## Recommended Mapping

| Skill file | Skill folder | Description keywords |
|---|---|---|
| `flutter-clean-architecture.md` | `flutter-architecture/` | Scaffolding feature modules, Clean Architecture layers |
| `flutter-bloc-pattern.md` | `flutter-bloc/` | BLoC state management, events, states |
| `flutter-cubit-pattern.md` | `flutter-cubit/` | Cubit lightweight state management |
| `flutter-repository-pattern.md` | `flutter-repository/` | Data layer, API, DTOs, mappers, repositories |
| `flutter-di-pattern.md` | `flutter-di/` | Dependency injection, service locator |
| `flutter-routing.md` | `flutter-routing/` | go_router, routes, guards, navigation |
| `flutter-localization.md` | `flutter-localization/` | ARB files, l10n, translations, plurals |
| `flutter-testing.md` | `flutter-testing/` | Unit tests, BLoC tests, widget tests, mocktail |

## How It Works

The agent uses progressive disclosure:

1. **Discovery** — on conversation start, the agent sees all skill names and descriptions
2. **Activation** — if a skill looks relevant, the agent reads the full `SKILL.md`
3. **Execution** — the agent follows the instructions while working on your task

You don't need to explicitly ask the agent to use a skill — it decides based on context. You can also mention a skill by name to ensure it's used.

## Tips

- Write clear, keyword-rich descriptions so the agent can match skills to tasks
- Keep each skill focused on one concern
- You can include optional `scripts/`, `examples/`, or `resources/` folders alongside `SKILL.md`

For full details, see the [Antigravity Skills documentation](https://antigravity.google/docs/skills).
