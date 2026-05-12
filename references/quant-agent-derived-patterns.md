# Quant-Agent Derived Patterns

## Purpose

Capture reusable ideas from the local `quant_agent` implementation and tests, then apply them in a lead-worker orchestration workflow.

## Patterns Worth Reusing

- Iteration artifacts:
  - Produce per-round summary and global trace outputs.
  - Maintain leaderboard and SOTA snapshots for factor and model tracks.
- Dual acceptance logic:
  - Relative improvement against best baseline.
  - Absolute gates for ARR, IC, IR, and max drawdown.
- Adaptive action policy:
  - Switch between factor and model tracks using trace-informed scheduling.
- Selective history injection:
  - Keep same-action history and latest accepted opposite-action sample.
- Runtime-first feedback:
  - Detect timeout, return-code failures, and runtime error signatures.
  - Emit structured feedback with metric deltas and next-hypothesis guidance.
- Fast validation stage:
  - Run quick-smoke settings before full training and backtest.
- Deterministic overrides:
  - Keep explicit runtime overrides higher priority than quick-smoke defaults.

## Adoption Boundaries

- Replace regex-heavy workflow editing with structured YAML updates where possible.
- Upgrade single-score ranking to constrained multi-objective acceptance.
- Keep platform assumptions explicit when moving beyond Windows-local runtime.

## Operational Translation for This Skill

- Require evidence package per worker task:
  - commands, diffs, metrics, and risk notes.
- Reject any result that improves one metric but violates hard risk gates.
- Separate "exploration success" from "promotion readiness":
  - exploration can pass on relative improvement.
  - promotion requires all absolute gates.
- Add runtime-budget discipline:
  - smoke first
  - optimize obvious hot paths before full-run scaling
  - treat unnecessary long runtimes as an implementation defect, not just a compute issue
