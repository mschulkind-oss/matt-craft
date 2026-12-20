---
title: "matt-craft Operating Principles"
status: accepted
stage: CURRENT
summary: "Dogfooded engineering principles, matt-craft-specific invariants, trade-off tie-breakers, and standing rulings with enforcement pointers."
---

# matt-craft Operating Principles

These principles govern how `matt-craft` itself is authored, tested, and evolved. General engineering principles link to their canonical cards in `skills/engineering-principles/references/`; `matt-craft`-specific invariants and standing rulings stay local with explicit enforcement pointers.

## Adopted General Principles

| Principle | One-line rule & sharp test | Canonical card |
| :--- | :--- | :--- |
| `principle-zero` | Fix recurring violations structurally, never "remember next time." **Sharp test:** *Does this fix remove a decision someone has to remember, or does it add one?* | [principle-zero](../skills/engineering-principles/references/principle-zero.md) |
| `plain-language-output` | Write reader-facing output in plain prose using the reader's terms, never internal jargon or symbol names. **Sharp test:** *Could a smart user who has never opened this repository read this message once and know what happened and what to do next?* | [plain-language-output](../skills/engineering-principles/references/plain-language-output.md) |
| `prose-plus-mechanical-enforcement` | Pair flexible prose judgment with non-bypassable mechanical checkpoints across harnesses and CLI gates. **Sharp test:** *If an agent is tired, compacted, or rushing, can it skip this required step and still report completion?* | [prose-plus-mechanical-enforcement](../skills/engineering-principles/references/prose-plus-mechanical-enforcement.md) |
| `happy-path-principle` | Never dead-end a user: every failure, refusal, empty state, and success names the concrete next step. **Sharp test:** *Can the user act on this message right now, without doing any research, and reach what they originally asked for?* | [happy-path-principle](../skills/engineering-principles/references/happy-path-principle.md) |

## `matt-craft`-Specific Invariants

1. **Portable, self-contained skills.** Skills express generic craft only — no private paths, organization internals, external tracker IDs, or mandatory companion-tool wiring.
   - **Enforced by:** `scripts/check-skills`, `uvx vantage-check`, and [the charter](charter.md).
2. **Strict briefing budget.** `briefing/document-lifecycle.md` stays within 20 lines and 1,200 bytes and names every skill in `skills/`.
   - **Enforced by:** `tests/briefing.test.sh` (run by `just done`).
3. **Uniform six-part principle cards.** Every card under `skills/engineering-principles/references/` carries the exact six-part heading structure and is indexed in `skills/engineering-principles/SKILL.md`.
   - **Enforced by:** `tests/engineering-principles.test.sh`.
4. **Verified doc specimens.** Embedded Open Question and status-line examples in skills and references are extracted and tested against the real checker rather than drifting as unverified prose.
   - **Enforced by:** `tests/status-lines.test.sh` and `tests/question-examples.test.py`.
5. **Worked examples, not mandates.** Language, stack, and companion-tool picks are offered as concrete examples with rationales rather than prescriptions.
   - **Enforced by:** [the charter](charter.md) and review.

## Trade-Off Tie-Breakers

When two valid goals conflict, apply these tie-breakers in order:

1. **Plain human readability** over clever syntax or machine-only shorthand.
2. **Mechanical checks** over prose reminders (`principle-zero`).
3. **Portable generic craft** over coupling to a single companion tool or personal stack.

## Standing Rulings

- **2026-12-20 — Adjacent-neighbor charter framing and clean foundational docs.** Project charters name only adjacent neighbors with real scope tension (generic role first, mainstream alternatives alongside companion tools) and keep tracked foundational docs free of external tracker IDs.
  - **Enforced by:** `skills/project-charter/SKILL.md` and [the charter](charter.md).
- **2026-12-13 — Six-part principle card shape and briefing ceiling.** Every promoted general principle card uses the uniform six-part structure, and `briefing/document-lifecycle.md` stays ≤ 20 lines / ≤ 1,200 bytes.
  - **Enforced by:** `tests/engineering-principles.test.sh` and `tests/briefing.test.sh`.
