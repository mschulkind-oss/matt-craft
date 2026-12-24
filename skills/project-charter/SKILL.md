---
name: project-charter
description: Use when authoring, revising, or auditing a repository's foundational docs (docs/charter.md, docs/operating-principles.md, docs/roadmap.md, docs/glossary.md) through structured intent elicitation.
---

# Project Charter & Foundational Docs

Every software repository needs four foundational documents so a maintainer, contributor, or coding agent can understand what the project is for, what it refuses to own, how trade-offs are decided, what comes next, and what its terms mean without reverse-engineering source code.

## Foundational Docs

| File | Owns |
| :--- | :--- |
| `docs/charter.md` | Core value / thesis, working model or pillars, state/storage/ephemerality model, non-goals, and a **"What Stays Out"** boundary table naming adjacent tools or layers. |
| `docs/operating-principles.md` | Adopted general principles (inline 1-sentence rule + sharp test + canonical link) and project-specific invariants, trade-off tie-breakers, and dated standing rulings with **Enforced by:** notes. |
| `docs/roadmap.md` | Canonical primary roadmap (priority and sequencing rationale), linking any area or subsystem roadmaps (`docs/roadmaps/<area>.md` or `docs/<area>/roadmap.md`). |
| `docs/glossary.md` | Domain terms with explicit boundary exclusions (see `vantage-docs` *Defined Terms* and `engineering-principles` `definitions-survive-substitution`). |

Also add a one-line docs pointer near the top of `AGENTS.md` so contributors and agents without external skills installed find the foundational docs immediately:

```markdown
Docs: [charter](docs/charter.md), [operating principles](docs/operating-principles.md), [roadmap](docs/roadmap.md), [glossary](docs/glossary.md).
```

### Charter & Workflow Charter Alignment

A repository's `docs/charter.md` and an orchestrator's pluggable workflow charter (for example, a `git-landing` or triage execution definition) describe the same concept at two altitudes: the project charter states what the system is and how it should evolve; a workflow charter is the executable slice that turns those boundaries into queues, gates, and completion rules. Keep them aligned rather than inventing separate vocabularies.

### Naming Adjacent Tools ("What Stays Out")

- **Keep thesis, working model, and numbered non-goals standalone:** Write them in generic, tool-agnostic terms so the project makes complete sense to someone using it solo or with different neighbors. Avoid weaving sibling tool names into numbered non-goals.
- **List only adjacent neighbors with real scope tension:** In the `"What Stays Out"` table, include only neighboring layers or tools where scope could actually bleed. Do not clone a full portfolio or suite inventory into every repository's charter.
- **Lead with the generic role, then cite concrete examples (`such as <Tool>`):** State the boundary by category first, and link public sibling tools as illustrative examples (never name private repositories in a public charter).
- **Define seams by center of gravity, allowing standalone overlap:** When tools are optional and independently useful, acknowledge that they can touch at the edges when used solo, while staying in their own center of gravity when paired.

### Operating Principles: Two Valid Shapes

1. **Adopted general principles (never duplicate full prose):** List only the general principles from `engineering-principles` that actively govern this repository in a compact table carrying the **1-sentence rule + sharp test inline** alongside a link to the canonical card. External contributors and cold agents get actionable rules without fetching external docs, while the full doctrine stays single-source. Always re-read each cited principle card's sharp test in-turn before quoting or summarizing it, rather than paraphrasing from memory or a compacted summary.
2. **Project-specific invariants & standing rulings:**
   - **Single-file shape** (small and medium repos): state all project-specific invariants, trade-off tie-breakers, and dated standing rulings directly in `docs/operating-principles.md`, each naming what enforces it today (type, test, CI check, or convention).
   - **Index / summary shape** (large repos with deep `docs/reference/*` principle or ruling pages): keep `docs/operating-principles.md` as the concise top-level index summarizing each invariant or ruling in one line and linking the canonical reference page.

---

## Elicitation Procedure

Authoring foundational docs is an intent-elicitation exercise, not a code-summarization task. Follow this sequence for whoever maintains the project:

### 1. Recon first ("Look Before You Ask")

Read `README.md`, `AGENTS.md`, any existing proto-charters (`VISION.md`, `motivations.md`, `founding.md`, `direction.md`), existing principle or ruling docs, and recent design docs or roadmaps. When the repository belongs to a larger suite or has known adjacent tools, also read their published `docs/charter.md` (via public repository URLs or a shared charter catalog) before asking questions so audience, terminology, and neighbor seams stay aligned instead of drifting across repositories. Treat existing source code as forensic evidence of what currently runs, not as authority for what the maintainer intends (`architecture-realignment`). Summarize what the repository already claims and flag contradictions, missing neighbor boundaries, or unstated ephemerality assumptions before asking anything.

### 2. Socratic elicitation (one question at a time)

Ask open-ended questions first, one at a time, building on the maintainer's answers and your recon findings. Never invent intent silently from code. Cover:
- **Core value & audience:** Why this exists, who it serves, and what success looks like.
- **Non-goals & neighbor boundaries:** What this project explicitly refuses to own, and the center-of-gravity seams with adjacent tools or layers where scope could bleed (allowing overlap when each runs standalone, and framing `"What Stays Out"` rows as `generic role (such as <Tool>)` rather than cloning a full suite org chart).
- **State, storage & ephemerality:** What state is canonical on disk or remote, what is ephemeral/rebuildable, and what stays local vs. shared.
- **Trade-off tie-breakers & standing rulings:** When two valid engineering goals conflict (for example, throughput vs. latency, strictness vs. ergonomics), which wins—and what enforces that ruling today.

### 3. Chunked playback (200–300 words)

After covering each area, play back a 200–300 word draft section separating what the maintainer stated from what you proposed (and why). Ask what is wrong or missing before moving to the next section.

### 4. General-vs-local filter

When an elicited principle applies across projects rather than only to this repository, flag it for `engineering-principles` instead of burying a one-off copy locally. In `docs/operating-principles.md`, keep only the inline sharp test + canonical link for general rules, and keep tool-specific rules local.

### 5. Write, absorb, and verify

1. Write `docs/charter.md`, `docs/operating-principles.md`, `docs/roadmap.md` (migrating any misplaced root `roadmap.md` if appropriate), and `docs/glossary.md`. Keep external issue/ticket tracker IDs out of tracked foundational docs (`docs/charter.md`, `docs/operating-principles.md`, `docs/roadmap.md`, and any `docs/roadmaps/*.md`) — tracker IDs belong in the tracker's own store.
2. Before retiring or deleting any proto-charter (`VISION.md`, `motivations.md`), perform a section-by-section absorption check (`doc-janitor`) and rewrite inbound links in the same change.
3. Add the one-line `Docs:` pointer to `AGENTS.md`.
4. Verify links and formatting with `vantage-check` (and any repository audit command).

---

## Propagating Principle Changes to Design Docs

Whenever an adopted principle, local invariant, trade-off tie-breaker, or standing ruling in `docs/operating-principles.md` is added, revised, or retired, bring the repository's active design docs into compliance in the same pass:

1. **Fan out cheap scouts:** Launch cheap, read-only search/scout passes across `docs/design/`, `docs/plans/`, `docs/reference/`, and `docs/roadmap.md` (skipping `archive/`) to locate every document referencing the affected concept, relying on the retired behavior, or contradicting the new rule.
2. **Reconcile with judgment (never blind find-and-replace):**
   - **Direct compliance update:** For straightforward stale assumptions, thresholds, or wording, update the active design doc and record the adjustment in its decision ledger.
   - **Real trade-off or architectural tension:** Open or update an explicit Open Question (`OQ-*`) in the design doc and surface it to the maintainer rather than silently rewriting architecture.
   - **Shipped code now out of compliance:** Record a follow-up migration or repair item on `docs/roadmap.md` (keeping system and reference docs truthful about what currently runs until the code changes).
3. **Verify:** Run `vantage-check` (and any repository audit command) so links, status lines, and open-question ledgers stay clean.
