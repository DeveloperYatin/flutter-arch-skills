# Roo Code Setup

Roo Code uses `.roo/rules/` directory or a single `.roorules` file at the project root.

## Setup (Directory — Recommended)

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

## Mode-Specific Rules

Roo Code supports mode-specific directories. For example, rules that only apply in "code" mode:

```
.roo/rules-code/
├── flutter-clean-architecture.md
└── flutter-bloc-pattern.md
```

Roo Code also supports global rules at `~/.roo/rules/` that apply across all projects.
