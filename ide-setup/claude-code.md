# Claude Code Setup

Claude Code reads `CLAUDE.md` at the project root automatically at the start of every session.

## Setup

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
