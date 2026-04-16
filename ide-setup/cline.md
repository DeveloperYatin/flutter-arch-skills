# Cline Setup

Cline uses `.clinerules/` directory or a single `.clinerules` file at the project root.

## Setup (Directory — Recommended)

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

## Setup (Single File)

1. Create `.clinerules` in your project root
2. Combine all skill content into this single file

Cline also supports global rules at `~/Documents/Cline/Rules/` (macOS/Linux) that apply across all projects.
