# Flutter Architecture Skills

Reusable, project-agnostic skill files for AI assistants working on Flutter projects that follow Clean Architecture with BLoC.

These are plain markdown documents — they work with any AI-powered IDE, editor, or coding assistant (Cursor, Copilot, Kiro, Windsurf, Cline, Aider, etc.). Feed them as context to your AI tool of choice.

## Structure

```
skills/
├── README.md
├── architecture/                          # Core architecture patterns
│   ├── flutter-clean-architecture.md      # Full feature module structure and layer rules
│   ├── flutter-repository-pattern.md      # Data layer: data sources, DTOs, mappers, repos
│   └── flutter-di-pattern.md             # Dependency injection strategies
├── state-management/                      # State management patterns
│   └── flutter-bloc-pattern.md           # BLoC/Cubit: events, states, implementation
├── navigation/                            # Routing and navigation
│   └── flutter-routing.md               # go_router: routes, guards, transitions
├── localization/                          # Internationalization
│   └── flutter-localization.md           # gen-l10n: ARB files, placeholders, plurals
└── testing/                               # Testing strategies
    └── flutter-testing.md                # Unit, BLoC, and widget testing with mocktail
```

## How to Use

### Option 1 — Drop into your project

Copy the `skills/` folder into your project root (or any location your AI tool reads as context). Most AI coding assistants automatically pick up markdown files in the workspace.

### Option 2 — Reference in chat

Attach or paste a specific skill file when asking your AI assistant to scaffold a feature, write tests, or follow a pattern.

### Option 3 — System prompt / rules

Include the content of relevant skill files in your AI tool's system prompt, custom instructions, or rules configuration:

| Tool | Where to add |
|---|---|
| **Cursor** | `.cursor/rules/` or project-level `.cursorrules` |
| **GitHub Copilot** | `.github/copilot-instructions.md` |
| **Kiro** | `.kiro/skills/` with `inclusion: manual` front matter |
| **Windsurf** | `.windsurfrules` |
| **Cline** | `.clinerules` |
| **Aider** | `.aider.conf.yml` conventions section |
| **Any tool** | Paste into system prompt or attach as context file |

## Skill Index

| Skill | Use when... |
|---|---|
| `flutter-clean-architecture` | Scaffolding a new feature module end-to-end |
| `flutter-bloc-pattern` | Implementing BLoC/Cubit state management |
| `flutter-repository-pattern` | Building the data layer (API, DTOs, mappers, repos) |
| `flutter-di-pattern` | Wiring dependencies (constructor injection, service locator) |
| `flutter-routing` | Adding or modifying routes with go_router |
| `flutter-localization` | Adding translatable strings or new languages |
| `flutter-testing` | Writing unit, BLoC, or widget tests |

## Design Principles

- **Generic**: no project-specific imports, class names, or package references
- **Actionable**: each skill includes code templates, checklists, and naming conventions
- **Layered**: skills are independent — use one or combine several for a full feature
- **IDE-agnostic**: plain markdown, no tool-specific front matter or syntax
- **Open-source ready**: drop into any Flutter Clean Architecture project

## Contributing

To add a new skill:

1. Pick the right category folder (or create a new one)
2. Create a markdown file named `flutter-<topic>.md`
3. Include: purpose, structure, code examples, naming conventions, checklist, common pitfalls
4. Keep it generic — use placeholder names like `Feature`, `Product`, `Item`
5. No IDE-specific syntax — plain markdown only
