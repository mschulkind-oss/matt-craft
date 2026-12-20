# Prose Plus Mechanical Enforcement — pair judgment with checkpoints

## Definition

Pure prose playbooks drift as sessions lengthen, while pure scripts break on novel ambiguity. Every recurring agentic or operational loop must pair flexible prose guidance (for judgment in context) with non-bypassable mechanical checkpoints (for preconditions, required evidence, and valid transitions).

## The Principle in One Move

Split each workflow into two explicit layers:

1. **Prose layer:** States what to inspect, compare, and judge in context, leaving room for diagnosis and trade-offs.
2. **Mechanical layer:** Enforces preconditions, schema/state-machine transitions, and required evidence artifacts in code, CLI gates, or harness hooks so an agent cannot silently skip a step, rubber-stamp its own work, or exit with unsettled obligations.

Where no mechanical check enforces a rule yet, state that gap explicitly rather than pretending prose alone guarantees compliance.

## The Sharp Test

> **If an agent is tired, compacted, or rushing, can it skip this required step and still report completion?**

If nothing in code, hooks, or schemas blocks completion, the rule is prose-only and will eventually be skipped.

## What This Isn't

- **Not replacing judgment with brittle scripts.** Scripts should verify *that* evidence was gathered, invariants hold, and transitions are legal—not hardcode how to diagnose a novel root cause.
- **Not duplicating `principle-zero`.** Principle Zero establishes *why* structural fixes beat reminders; this principle specifies the **two-layer architecture** (prose judgment + mechanical checkpoint) for workflows that genuinely need both.

## Failure Mode

A multi-step review or release checklist lives only in a markdown playbook. Long-running sessions compact, skip spawning an independent verifier, forget to re-arm a watcher, and declare the cycle clean from memory.

## Generic Example

```text
Prose only: "Before finishing, verify tests pass and update the audit log."
Two-layer:  Prose explains how to triage failures; the CLI `done` gate and
            harness stop-hook refuse exit unless test results and an audit
            record for the current commit SHA exist on disk.
```
