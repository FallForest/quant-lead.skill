# Parallel Agent Orchestration

## Why Parallel Agents Help

- Independent workstreams finish faster than a single sequential loop.
- Specialist workers improve local quality (for example factor logic vs CI fixes).
- A lead agent can keep global consistency while workers stay narrow.

## Tradeoffs

- More agents can increase merge conflicts and context drift.
- Coordination overhead grows quickly after moderate concurrency.
- Wrong decomposition can create rework that erases speed gains.

## Recommended Topologies

- Manager pattern (default):
  - One lead plans and reviews.
  - Worker agents execute scoped tasks.
  - Best for repos with strict ownership and quality gates.
- Handoff pattern:
  - Agents transfer control based on stage expertise.
  - Useful when scope is broad and not fully known at start.
- Hybrid:
  - Manager pattern for code changes.
  - Handoffs for exploratory research tasks.

## Concurrency Guidance

- Default to 3-5 workers for code changes.
- Use 1-2 workers for tightly coupled refactors.
- Expand only when file ownership is clearly disjoint.

## Conflict-Prevention Rules

- One file owner at a time.
- Explicit allowed-file list in each worker prompt.
- Mandatory `git diff` checks before and after each worker run.
- Serialize merge for any overlapping ownership.

## Verification Workflow

1. Run focused tests per worker output.
2. Run integration or regression tests after merging worker outputs.
3. Require lead review before commit.

## Source Notes

- Anthropic Claude Code docs discuss parallel subagents and coordinated agent teams:
  - https://docs.anthropic.com/en/docs/claude-code/sub-agents
  - https://code.claude.com/docs/en/agent-teams
- OpenAI multi-agent documentation describes manager and handoff patterns:
  - https://openai.github.io/openai-agents-python/multi_agent/
  - https://openai.github.io/openai-agents-python/ref/orchestration/
