# GitHub Copilot Setup

Copilot supports two levels of instruction files.

## Repository-Wide Instructions

1. Create `.github/copilot-instructions.md` in your project root
2. Combine the skill files you need into this single file (or reference the most important ones)
3. Enable in VS Code settings: `"github.copilot.chat.codeGeneration.useInstructionFiles": true`

## Path-Specific Instructions (Recommended)

1. Create `.github/instructions/` directory
2. Add one `.instructions.md` file per skill with `applyTo` frontmatter

```markdown
---
applyTo: "lib/modules/**/data/**/*.dart"
---

<!-- paste flutter-repository-pattern.md content here -->
```

## Recommended Mapping

| Skill file | Copilot instruction file | `applyTo` pattern |
|---|---|---|
| `flutter-clean-architecture.md` | `.github/instructions/architecture.instructions.md` | `lib/modules/**/*.dart` |
| `flutter-bloc-pattern.md` | `.github/instructions/bloc.instructions.md` | `lib/**/*bloc*.dart` |
| `flutter-cubit-pattern.md` | `.github/instructions/cubit.instructions.md` | `lib/**/*cubit*.dart` |
| `flutter-repository-pattern.md` | `.github/instructions/repository.instructions.md` | `lib/**/data/**/*.dart` |
| `flutter-testing.md` | `.github/instructions/testing.instructions.md` | `test/**/*.dart` |
