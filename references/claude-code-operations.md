# Claude Code Operations

## Responsibility Split

- Lead agent:
  - Define objective, constraints, ownership, and acceptance gates.
  - Approve or reject outputs based on evidence.
  - Do not execute implementation, test, or commit commands.
- Execution agents:
  - Run all implementation and verification commands through the selected worker backend.
  - Return command logs, diffs, and test outputs.
- Integrator agent:
  - Perform final staging and commit commands after lead approval.

## Worker Backend Choice

- Codex platform workers are internal subagents of the current app runtime.
- Claude workers in this skill mean external processes invoked by `claude -p`.
- Use Codex workers for fast repo-local parallel work and tight integration.
- Use Claude CLI workers when explicit process isolation, session continuity by ID, or command-level reproducibility matter more.

## Session Behavior in Practice

- `claude -p "<prompt>"`:
  - Run one non-interactive task and exit.
  - Use this as the default for isolated worker runs.
- `claude -c -p "<prompt>"`:
  - Continue the most recent conversation.
  - Use only when the same worker needs prior context.
- `claude -r "<session-id>" -p "<prompt>"`:
  - Resume an explicit prior session.
  - Use this for scripted multi-step continuation.

## Should You Clear Context on a Timer

- No fixed timer is needed.
- Prefer event-driven context management:
  - Continue same task and high context pressure: use `/compact`.
  - Switch to unrelated objective: use `/clear`.

## Recommended Command Sequence

For each execution worker cycle:

1. `claude -p "<scoped prompt>"`
2. `git diff --stat`
3. `git diff`
4. Targeted tests
5. Wider regression tests when risk is medium or high

Single-owner mode:

- Pre-run `git status --short` and `git diff` are optional per cycle.
- Use them at objective boundaries, before final integration, or when unexpected changes are detected.

## Capturing and Reusing Session IDs

Use JSON output when you need deterministic session tracking:

1. `claude -p "<task>" --output-format json`
2. Parse `session_id`
3. `claude -r "<session_id>" -p "<follow-up>"`

## Guardrails for Automation

- Use `--bare` for reproducible automation runs without local hooks and skills.
- Set permission mode explicitly by task type:
  - `--permission-mode acceptEdits` for implementation runs
  - `--permission-mode plan` for analysis-only runs
- Set limits for unattended jobs:
  - `--max-turns`
  - `--max-budget-usd`
- Keep prompts explicit on file ownership and test requirements.

## Parallel Worker Hygiene

- Use independent file ownership per worker.
- Serialize workers when file ownership overlaps.
- Prefer separate working directories or worktrees for large parallel changes.
- Merge only after per-worker tests pass.
- Keep lead and execution roles separate to avoid hidden coupling.

## Source Links

- CLI usage and session flags:
  - https://code.claude.com/docs/en/cli-usage
- Slash commands for context operations:
  - https://code.claude.com/docs/en/commands
- Agent teams and orchestration patterns:
  - https://code.claude.com/docs/en/agent-teams
