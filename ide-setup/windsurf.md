# Windsurf Setup

Windsurf uses a `.windsurfrules` file at the project root and supports a `rules/` directory.

## Setup (Single File)

1. Create `.windsurfrules` in your project root
2. Combine the skill files you need into this single file, separated by headers

```markdown
# Flutter Clean Architecture
<!-- paste content -->

# Flutter BLoC Pattern
<!-- paste content -->
```

## Setup (Directory)

If supported in your version:

1. Create `.windsurf/rules/` in your project root
2. Place each skill file as a separate `.md` file inside

**Tip:** Windsurf also supports a global rules file at `~/.windsurf/global_rules.md` for rules you want across all projects.
