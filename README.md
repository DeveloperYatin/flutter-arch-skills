# Flutter Architecture Skills

Reusable, project-agnostic skill files for AI assistants working on Flutter projects that follow Clean Architecture with BLoC.

These are plain markdown documents — they work with any AI-powered IDE, editor, or coding assistant. Feed them as context to your AI tool of choice.

## Structure

```
├── README.md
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
└── testing/
    └── flutter-testing.md                 # Unit, BLoC, and widget testing with mocktail
```

## Quick Start

### 1. Clone or download this repo

```bash
git clone https://github.com/<your-org>/flutter-architecture-skills.git
```

### 2. Set up for your IDE

Follow the instructions for your specific tool below. Most setups take under 2 minutes.

---

## IDE Setup Guide

### Cursor

Cursor uses `.mdc` rule files inside `.cursor/rules/`. Each file has YAML frontmatter controlling when the rule activates.

**Setup:**

1. Create `.cursor/rules/` in your project root
2. Copy each skill file as a `.mdc` file with frontmatter

```markdown
---
description: Flutter Clean Architecture patterns for feature scaffolding
globs: "lib/modules/**/*.dart"
alwaysApply: false
---

<!-- paste skill content here -->
```

**Rule types:**
- `alwaysApply: true` — included in every prompt (use for core architecture rules)
- `alwaysApply: false` with `globs` — auto-included when matching files are in context
- `alwaysApply: false` without `globs` — available as manual context via `@rules`

**Recommended mapping:**

| Skill file | Cursor rule | Activation |
|---|---|---|
| `flutter-clean-architecture.md` | `flutter-architecture.mdc` | `alwaysApply: true` |
| `flutter-bloc-pattern.md` | `flutter-bloc.mdc` | `globs: "lib/**/*bloc*.dart"` |
| `flutter-cubit-pattern.md` | `flutter-cubit.mdc` | `globs: "lib/**/*cubit*.dart"` |
| `flutter-repository-pattern.md` | `flutter-repository.mdc` | `globs: "lib/**/data/**/*.dart"` |
| `flutter-di-pattern.md` | `flutter-di.mdc` | `globs: "lib/**/*dependencies*.dart"` |
| `flutter-routing.md` | `flutter-routing.mdc` | `globs: "lib/**/route*/**/*.dart"` |
| `flutter-localization.md` | `flutter-localization.mdc` | `globs: "lib/localization/**"` |
| `flutter-testing.md` | `flutter-testing.mdc` | `globs: "test/**/*.dart"` |

---

### GitHub Copilot

Copilot supports two levels of instruction files.

**Repository-wide instructions:**

1. Create `.github/copilot-instructions.md` in your project root
2. Combine the skill files you need into this single file (or reference the most important ones)
3. Enable in VS Code settings: `"github.copilot.chat.codeGeneration.useInstructionFiles": true`

**Path-specific instructions (recommended):**

1. Create `.github/instructions/` directory
2. Add one `.instructions.md` file per skill with `applyTo` frontmatter

```markdown
---
applyTo: "lib/modules/**/data/**/*.dart"
---

<!-- paste flutter-repository-pattern.md content here -->
```

**Recommended mapping:**

| Skill file | Copilot instruction file | `applyTo` pattern |
|---|---|---|
| `flutter-clean-architecture.md` | `.github/instructions/architecture.instructions.md` | `lib/modules/**/*.dart` |
| `flutter-bloc-pattern.md` | `.github/instructions/bloc.instructions.md` | `lib/**/*bloc*.dart` |
| `flutter-cubit-pattern.md` | `.github/instructions/cubit.instructions.md` | `lib/**/*cubit*.dart` |
| `flutter-repository-pattern.md` | `.github/instructions/repository.instructions.md` | `lib/**/data/**/*.dart` |
| `flutter-testing.md` | `.github/instructions/testing.instructions.md` | `test/**/*.dart` |

---

### Kiro

Kiro uses steering files in `.kiro/steering/` with YAML frontmatter controlling inclusion behavior.

**Setup:**

1. Create `.kiro/steering/` in your project root
2. Copy each skill file with appropriate frontmatter

**Always included (core rules):**

```markdown
---
inclusion: always
---

<!-- paste flutter-clean-architecture.md content here -->
```

**Conditionally included (when matching files are opened):**

```markdown
---
inclusion: fileMatch
fileMatchPattern: "lib/**/*bloc*.dart"
---

<!-- paste flutter-bloc-pattern.md content here -->
```

**Manually included (via `#` context key in chat):**

```markdown
---
inclusion: manual
---

<!-- paste flutter-testing.md content here -->
```

**Recommended mapping:**

| Skill file | Steering file | Inclusion |
|---|---|---|
| `flutter-clean-architecture.md` | `flutter-architecture.md` | `always` |
| `flutter-bloc-pattern.md` | `flutter-bloc.md` | `fileMatch: "lib/**/*bloc*.dart"` |
| `flutter-cubit-pattern.md` | `flutter-cubit.md` | `fileMatch: "lib/**/*cubit*.dart"` |
| `flutter-repository-pattern.md` | `flutter-repository.md` | `fileMatch: "lib/**/data/**/*.dart"` |
| `flutter-di-pattern.md` | `flutter-di.md` | `fileMatch: "lib/**/*dependencies*.dart"` |
| `flutter-routing.md` | `flutter-routing.md` | `fileMatch: "lib/**/route*/**/*.dart"` |
| `flutter-localization.md` | `flutter-localization.md` | `fileMatch: "lib/localization/**"` |
| `flutter-testing.md` | `flutter-testing.md` | `manual` |

Kiro steering files also support referencing other files with `#[[file:<path>]]` syntax, so you can link to your OpenAPI spec or GraphQL schema directly from a steering file.

---

### Windsurf

Windsurf uses a `.windsurfrules` file at the project root and supports a `rules/` directory.

**Setup (single file):**

1. Create `.windsurfrules` in your project root
2. Combine the skill files you need into this single file, separated by headers

```markdown
# Flutter Clean Architecture
<!-- paste content -->

# Flutter BLoC Pattern
<!-- paste content -->
```

**Setup (directory — if supported in your version):**

1. Create `.windsurf/rules/` in your project root
2. Place each skill file as a separate `.md` file inside

**Tip:** Windsurf also supports a global rules file at `~/.windsurf/global_rules.md` for rules you want across all projects.

---

### Cline

Cline uses `.clinerules/` directory or a single `.clinerules` file at the project root.

**Setup (directory — recommended):**

1. Create `.clinerules/` directory in your project root
2. Copy each skill file directly into the directory

```
.clinerules/
├── flutter-clean-architecture.md
├── flutter-bloc-pattern.md
├── flutter-cubit-pattern.md
├── flutter-repository-pattern.md
├── flutter-di-pattern.md
├── flutter-routing.md
├── flutter-localization.md
└── flutter-testing.md
```

**Setup (single file):**

1. Create `.clinerules` in your project root
2. Combine all skill content into this single file

Cline also supports global rules at `~/Documents/Cline/Rules/` (macOS/Linux) that apply across all projects.

---

### Roo Code

Roo Code uses `.roo/rules/` directory or a single `.roorules` file at the project root.

**Setup (directory — recommended):**

1. Create `.roo/rules/` in your project root
2. Copy each skill file into the directory (files are loaded alphabetically by filename)

```
.roo/rules/
├── 01-flutter-clean-architecture.md
├── 02-flutter-bloc-pattern.md
├── 03-flutter-cubit-pattern.md
├── 04-flutter-repository-pattern.md
├── 05-flutter-di-pattern.md
├── 06-flutter-routing.md
├── 07-flutter-localization.md
└── 08-flutter-testing.md
```

**Mode-specific rules:**

Roo Code supports mode-specific directories. For example, rules that only apply in "code" mode:

```
.roo/rules-code/
├── flutter-clean-architecture.md
└── flutter-bloc-pattern.md
```

Roo Code also supports global rules at `~/.roo/rules/` that apply across all projects.

---

### Claude Code

Claude Code reads `CLAUDE.md` at the project root automatically at the start of every session.

**Setup:**

1. Create `CLAUDE.md` in your project root
2. Add a concise summary of the most critical architecture rules (keep under 200 lines)
3. Reference the full skill files in chat when needed

```markdown
# Project Conventions

## Architecture
- Clean Architecture: Presentation → Domain ← Data
- Domain layer has zero dependencies on Flutter or external packages
- One use case per business action with a single `call()` or `execute()` method

## State Management
- BLoC for complex event-driven flows, Cubit for simple state
- Events use sealed classes, states use status enum + copyWith

## Data Layer
- Repository pattern: abstract interface in domain, implementation in data
- DTOs are nullable, mappers handle defaults
- Response conversion chain: Network → Repository → UseCase → BLoC State

<!-- For full details, reference the skill files in chat -->
```

For deeper context during a session, use `/read` to load specific skill files:

```
/read architecture/flutter-clean-architecture.md
```

---

### Aider

Aider uses a `CONVENTIONS.md` file loaded via `--read` flag or configured in `.aider.conf.yml`.

**Setup:**

1. Create `CONVENTIONS.md` in your project root (combine the skill files you need)
2. Load it automatically via config:

```yaml
# .aider.conf.yml
read: CONVENTIONS.md

# or load multiple files
read:
  - architecture/flutter-clean-architecture.md
  - state-management/flutter-bloc-pattern.md
  - testing/flutter-testing.md
```

3. Or load manually per session:

```bash
aider --read architecture/flutter-clean-architecture.md lib/modules/login/
```

Files loaded with `--read` are marked read-only and cached if prompt caching is enabled.

---

### Any Other AI Tool

These are plain markdown files. For any AI coding assistant not listed above:

1. **Attach as context** — drag the relevant skill file into the chat
2. **Paste into system prompt** — copy the content into your tool's custom instructions or system prompt field
3. **Reference in conversation** — paste the relevant section when asking the AI to scaffold a feature, write tests, or follow a pattern

---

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

To add a new skill:

1. Pick the right category folder (or create a new one)
2. Create a markdown file named `flutter-<topic>.md`
3. Include: purpose, structure, code examples, naming conventions, checklist, common pitfalls
4. Keep it generic — use placeholder names like `Feature`, `Product`, `Item`
5. No IDE-specific syntax — plain markdown only
6. Update this README with the new skill in the index and IDE mapping tables

## License

See [LICENSE](LICENSE) for details.
