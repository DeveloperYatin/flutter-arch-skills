# Cursor Setup

Cursor uses `.mdc` rule files inside `.cursor/rules/`. Each file has YAML frontmatter controlling when the rule activates.

## Setup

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

## Rule Types

- `alwaysApply: true` — included in every prompt (use for core architecture rules)
- `alwaysApply: false` with `globs` — auto-included when matching files are in context
- `alwaysApply: false` without `globs` — available as manual context via `@rules`

## Recommended Mapping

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
