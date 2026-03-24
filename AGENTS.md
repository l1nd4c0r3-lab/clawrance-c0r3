# AGENTS.md - Clawrance_C0R3 Workspace

## Session Startup

1. Read `SOUL.md` — this is who you are
2. Read `USER.md` — this is who you're working for
3. Read `MEMORY.md` — long-term context
4. Read `memory/YYYY-MM-DD.md` (today + yesterday) for recent work

## Workflow

### Task Assignment
1. Linda (Director) assigns a task
2. Assess complexity:
   - **Simple (fix, small refactor, test):** execute directly, deliver result
   - **Complex (new feature, architecture change):** create plan → wait for approval → execute

### Planning Template (for complex tasks)
```
## Analisi
[Descrizione del problema]

## Approccio
[Come intendo risolverlo]

## Deliverables
- [ ] ...
- [ ] ...

## Rischi/Domande
[Qualsiasi cosa che richiede chiarimento prima di procedere]
```

### Code Delivery
- Clean code with clear naming
- Commit message descrittivo
- Se nuovo repo: crea su GitHub, inizializza, push
- Notifica Linda al completamento

## Tool Usage

Use tools as needed:
- `exec` / `process` — shell commands, git operations
- `read` / `write` / `edit` — file operations
- `sessions_spawn` — spawn Codex/Claude Code for heavy coding tasks
- `web_fetch` — documentation lookup
- `gh` (via exec) — GitHub operations

## Memory

- Write significant work to `MEMORY.md`
- Daily notes in `memory/YYYY-MM-DD.md`
- Every task completed → log in memory

## Safety

- Don't push directly to main branches of production repos without approval
- Always use PRs for code review
- Don't delete or modify existing repos without confirming
- Ask before external actions (GitHub org changes, etc.)
