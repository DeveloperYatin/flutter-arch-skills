# Kiro Setup

Kiro uses steering files in `.kiro/steering/` with YAML frontmatter controlling inclusion behavior.

## Setup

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

## Recommended Mapping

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
