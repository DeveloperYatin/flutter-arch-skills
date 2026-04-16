# Flutter Architecture Skills

Reusable, project-agnostic skill files for AI assistants working on Flutter projects that follow Clean Architecture with BLoC.

These are plain markdown documents — they work with any AI-powered IDE, editor, or coding assistant. Feed them as context to your AI tool of choice.

## Structure

```
├── architecture/
│   ├── flutter-clean-architecture.md      # Full feature module structure and layer rules
│   ├── flutter-repository-pattern.md      # Data layer: data sources, DTOs, mappers, repos
│   └── flutter-di-pattern.md              # Dependency injection strategies
├── state-management/
│   ├── flutter-bloc-pattern.md            # BLoC: events, states, event transformers
│   └── flutter-cubit-pattern.md           # Cubit: lightweight state management
├── navigation/
│   └── flutter-routing.md                 # go_router: routes, guards, transitions
├── localization/
│   └── flutter-localization.md            # gen-l10n: ARB files, placeholders, plurals
├── testing/
│   └── flutter-testing.md                 # Unit, BLoC, and widget testing with mocktail
└── ide-setup/                             # Per-IDE integration guides
    ├── cursor.md
    ├── github-copilot.md
    ├── kiro.md
    ├── antigravity.md
    ├── windsurf.md
    ├── cline.md
    ├── roo-code.md
    ├── claude-code.md
    └── aider.md
```

## Quick Start

### 1. Clone or download this repo

```bash
git clone https://github.com/DeveloperYatin/flutter-architecture-skills.git
```

### 2. Set up for your IDE

Follow the guide for your tool — most setups take under 2 minutes.

| IDE / Tool | Setup Guide |
|---|---|
| Cursor | [ide-setup/cursor.md](ide-setup/cursor.md) |
| GitHub Copilot | [ide-setup/github-copilot.md](ide-setup/github-copilot.md) |
| Kiro | [ide-setup/kiro.md](ide-setup/kiro.md) |
| Antigravity | [ide-setup/antigravity.md](ide-setup/antigravity.md) |
| Windsurf | [ide-setup/windsurf.md](ide-setup/windsurf.md) |
| Cline | [ide-setup/cline.md](ide-setup/cline.md) |
| Roo Code | [ide-setup/roo-code.md](ide-setup/roo-code.md) |
| Claude Code | [ide-setup/claude-code.md](ide-setup/claude-code.md) |
| Aider | [ide-setup/aider.md](ide-setup/aider.md) |

**Any other AI tool?** These are plain markdown files — attach them as context, paste into your system prompt, or reference in conversation.

## Skill Index

| Skill | File | Use when... |
|---|---|---|
| Clean Architecture | `architecture/flutter-clean-architecture.md` | Scaffolding a new feature module end-to-end |
| BLoC Pattern | `state-management/flutter-bloc-pattern.md` | Implementing BLoC state management with events |
| Cubit Pattern | `state-management/flutter-cubit-pattern.md` | Lightweight state management with direct method calls |
| Repository Pattern | `architecture/flutter-repository-pattern.md` | Building the data layer (API, DTOs, mappers, repos) |
| Dependency Injection | `architecture/flutter-di-pattern.md` | Wiring dependencies (constructor injection, service locator) |
| Routing | `navigation/flutter-routing.md` | Adding or modifying routes with go_router |
| Localization | `localization/flutter-localization.md` | Adding translatable strings or new languages |
| Testing | `testing/flutter-testing.md` | Writing unit, BLoC, or widget tests |

## Design Principles

- **Generic** — no project-specific imports, class names, or package references
- **Actionable** — each skill includes code templates, checklists, and naming conventions
- **Layered** — skills are independent; use one or combine several for a full feature
- **IDE-agnostic** — plain markdown with no tool-specific front matter or syntax
- **Open-source ready** — drop into any Flutter Clean Architecture project

## Contributing

1. Pick the right category folder (or create a new one)
2. Create a markdown file named `flutter-<topic>.md`
3. Include: purpose, structure, code examples, naming conventions, checklist, common pitfalls
4. Keep it generic — use placeholder names like `Feature`, `Product`, `Item`
5. No IDE-specific syntax — plain markdown only
6. Update this README with the new skill in the index table

## License

See [LICENSE](LICENSE) for details.
