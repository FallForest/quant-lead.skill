# Quant Lead Skill

`quant-project-lead` is a lightweight project-lead skill for quant R&D delivery.

It is designed for a lead-style agent that focuses on:

- objective rewriting
- task decomposition
- worker orchestration
- quant validation gates
- final go/no-go decisions

The lead is intentionally kept hands-off from direct business-code implementation.

## What It Covers

- Parallel worker coordination with strict file ownership
- Quant research acceptance gates for return, IC, IR, and drawdown
- Runtime-budget discipline with smoke-first execution
- Evidence-based review using diffs, tests, metrics, and risk notes
- Reusable patterns extracted from the local `quant_agent` implementation

## Repository Layout

```text
.
|- SKILL.md
|- README.md
|- agents/
|  |- openai.yaml
`- references/
   |- claude-code-operations.md
   |- parallel-agent-orchestration.md
   |- quant-agent-derived-patterns.md
   `- quant-research-playbook.md
```

## Install

Place this repository under your Codex skills directory, for example:

```bash
git clone https://github.com/FallForest/quant-lead.skill.git ~/.codex/skills/quant-lead.skill
```

Or copy the repository contents into an existing skill folder under `~/.codex/skills`.

## How To Use

Ask for the skill when you want a lead agent to manage quant work without directly implementing the business logic.

Example intents:

- "Use quant lead to coordinate a stronger benchmark for DoubleEnsemble."
- "Use quant lead to split factor, model, and verifier workstreams."
- "Use quant lead to enforce ARR, IC, IR, and drawdown gates before promotion."

## Design Notes

- The main skill file stays intentionally lean.
- Detailed operating rules live in `references/`.
- Worker backend is flexible: platform-native subagents and CLI workers are both allowed.
- The skill borrows several useful ideas from `quant_agent`, but does not blindly copy its implementation details.
