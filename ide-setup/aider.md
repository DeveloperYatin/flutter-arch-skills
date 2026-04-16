# Aider Setup

Aider uses a `CONVENTIONS.md` file loaded via `--read` flag or configured in `.aider.conf.yml`.

## Setup

1. Create `CONVENTIONS.md` in your project root (combine the skill files you need)
2. Load it automatically via config:

```yaml
# .aider.conf.yml — single file
read: CONVENTIONS.md
```

Or load multiple files directly:

```yaml
# .aider.conf.yml — multiple files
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
