---
title: "matt-craft Glossary"
status: accepted
stage: CURRENT
summary: "Canonical definitions for matt-craft terms with explicit boundary exclusions."
---

# matt-craft Glossary

Canonical definitions for `matt-craft` domain terms. Each definition must survive substitution in specs and skills; exclusions mark the boundary against neighboring concepts.

- **Skill** — A self-contained Markdown instruction module under `skills/<name>/SKILL.md` (with optional `references/`) loaded on demand when its YAML `description` trigger matches the task.
  - *Does not include:* Always-loaded pack briefings, runtime daemons, or host-specific configuration.
- **Briefing** — The short, always-loaded pointer file (`briefing/document-lifecycle.md`, ≤ 20 lines / ≤ 1,200 bytes) that routes agents to the right skill for each situation.
  - *Does not include:* Full skill procedures, reference tables, or repo-specific `AGENTS.md` instructions.
- **Project Spine** — The four foundational repository documents (`docs/charter.md`, `docs/operating-principles.md`, `docs/roadmap.md`, `docs/glossary.md`) plus a one-line `Docs:` pointer in `AGENTS.md`.
  - *Does not include:* Per-feature design docs, implementation plans, or external issue-tracker queues.
- **Document Lifecycle** — The progression of tracked engineering Markdown from exploration (`research` / `brainstorming` / `user-stories`) through settled decisions (`design-doc`), grounded build plans (`implementation-plan`), prioritization (`roadmap`), and evergreen system references (`system-doc` / `doc-constellation`).
  - *Does not include:* Ephemeral chat transcripts or external ticket comments.
- **Design Doc** — A repository document settling architectural choices, trade-offs, and explicit Open Questions before implementation begins.
  - *Does not include:* File-by-file build checklists (those belong in an implementation plan) or shipped system references.
- **Open Question (OQ)** — A tracked, unresolved decision inside a design doc (optionally annotated with an invisible HTML comment for tooling) that blocks or shapes implementation until settled.
  - *Does not include:* Casual prose doubts without an owner or decision path.
- **Decision Ledger** — The compact table inside a design doc recording settled choices, dates, and rationales so future readers do not re-litigate closed decisions.
  - *Does not include:* Full narrative history of rejected brainstorms.
- **Plan Seed** — The initial sketch of implementation notes created beside a design doc before acceptance, held back from execution until a planner grounds it against the repository tree.
  - *Does not include:* An accepted, build-ready implementation plan.
- **System Doc** — An evergreen reference document describing how a shipped subsystem works today, replacing graduated design docs.
  - *Does not include:* Unbuilt proposals or speculative future architecture.
- **Doc Constellation** — A coordinated 4–8 file reference directory under `docs/reference/<topic>/` used when a shipped subsystem outgrows a single system doc.
  - *Does not include:* Scattered unindexed notes or duplicated design docs.
- **Sharp Test** — A one-sentence yes/no diagnostic question attached to an operating principle so an engineer or agent can immediately tell whether a concrete change obeys or violates the rule.
  - *Does not include:* Vague aspirational slogans or multi-paragraph doctrine.
- **Two-Plane Verification** — Separating deterministic structural checks (which block pre-merge) from rolling-window duration/CPU budgets (which run without premature kill timeouts and trigger drift maintenance rather than flaky gate reds).
  - *Does not include:* Ad-hoc wall-clock timeouts that kill runs mid-flight before timing data is recorded.
