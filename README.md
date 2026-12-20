# matt-craft

> **Build for human understanding, and the agents will follow.**

`matt-craft` is an opinionated toolkit of workflow, documentation, and engineering-craft skills for working with coding agents at the level of **architecture, invariants, test strategy, and runtime behavior** rather than line-by-line source editing.

Coding agents are a force multiplier: what comes out scales directly with the clarity of what goes in. `matt-craft` is built around a **three-part closed loop** — **written design and decisions**, **closed-loop mechanical validation**, and **observable runtime behavior** — so every stage supplies the right level of specificity for an agent to check its own work while keeping the human in clear control.

### Four Areas of Focus

- **Design & Decisions** — A document lifecycle with Markdown's middle ground: structured enough for mechanical checks and agents, yet reading like plain documents engineers write for each other anyway, kept current and free of external tool leakage.
- **Runtime Visibility** — Rich, low-noise inspection surfaces (structured logs, telemetry, deep probes, timelines, truthful state) that speak in the same concepts as your mental model.
- **Agent-Friendly Stacks & Feedback Loops** — Worked examples (not prescriptions) of languages, linters, and live-reloading dev loops chosen for fast mechanical verification.
- **Decision Boundaries & Verification** — Mechanical enforcement over prose reminders, clear authority boundaries (mechanical vs. delegated vs. owner-only), independent verification, and two-loop structural improvement.

Read the **[Charter](docs/charter.md)** for the full working model and what stays out of scope (companion tools like [Vantage](https://github.com/mschulkind-oss/vantage), [Goldfish](https://github.com/mschulkind-oss/goldfish), [yolo-jail](https://github.com/mschulkind-oss/yolo-jail), [tillr](https://github.com/mschulkind-oss/tillr), and [Flapboard](https://github.com/mschulkind-oss/flapboard)).

---

## The Skills

| Skill | Trigger / Description |
| :--- | :--- |
| **[`agent-friendly-stacks`](skills/agent-friendly-stacks/SKILL.md)** | Use when choosing a language stack, setting up a local dev or live-reload loop, or picking linters and verification techniques (TDD, race detection, property testing, fuzzing, mutation testing) for a project built with coding agents. |
| **[`architecture-realignment`](skills/architecture-realignment/SKILL.md)** | Use when recovering a codebase or design from agentic divergence, realigning a drifted architecture across sessions, documents, and code, adopting a legacy codebase not born under matt-craft, or establishing a document-first target architecture when a system was built without a design doc. |
| **[`brainstorming`](skills/brainstorming/SKILL.md)** | Use when exploring, comparing, or ranking candidate ideas before choosing an architectural direction. |
| **[`design-doc`](skills/design-doc/SKILL.md)** | Use when designing or revising a feature, system, or architecture that requires settled decisions and explicit Open Questions. |
| **[`doc-constellation`](skills/doc-constellation/SKILL.md)** | Use when a shipped or graduated subsystem is too large for a single system-doc (> 250 lines or ≥ 3 coupled mechanisms) and needs a coordinated 4–8 file reference directory in docs/reference/<topic>/ so a designer or model can reason about the architecture without opening source code. |
| **[`doc-janitor`](skills/doc-janitor/SKILL.md)** | Use when a repository has a cluttered, drifted, or duplicated set of documents that needs shelf-level cleanup — inventorying files, fixing lying frontmatter status lines, merging or archiving superseded docs with section-by-section absorption checks, and rewriting inbound links. |
| **[`engineering-principles`](skills/engineering-principles/SKILL.md)** | Use when specifying a system's structure, its failure handling, its verification, or how an operator will observe and correct it. |
| **[`implementation-plan`](skills/implementation-plan/SKILL.md)** | Use when a settled design needs a concrete, file-by-file build hand-off grounded in the current repository tree. |
| **[`project-charter`](skills/project-charter/SKILL.md)** | Use when authoring, revising, or auditing a repository's four foundational docs (charter, operating principles, roadmap, and glossary) through structured intent elicitation. |
| **[`prose-style`](skills/prose-style/SKILL.md)** | Use when writing or editing any text a human will read, including messages, reports, commit messages, documents, blog drafts, alerts, and handoffs, to keep prose plain, direct, natural, and easy to scan. |
| **[`research`](skills/research/SKILL.md)** | Use when investigating, evaluating, comparing, or looking into a topic, tool, library, or design space for a project. |
| **[`roadmap`](skills/roadmap/SKILL.md)** | Use when prioritizing unfinished work with readable ordering reasons while source documents own planning state. |
| **[`system-doc`](skills/system-doc/SKILL.md)** | Use when documenting how an implemented system works, graduating a shipped design, or re-verifying a system reference. |
| **[`user-stories`](skills/user-stories/SKILL.md)** | Use when exploring a product or feature through realistic narrative workflows and the gaps they expose. |
| **[`vantage-docs`](skills/vantage-docs/SKILL.md)** | Use when authoring, formatting, reviewing, or render-verifying Markdown documentation for Vantage and GitHub. |

The pack also ships a briefing, [`briefing/document-lifecycle.md`](briefing/document-lifecycle.md), that names each skill by the situation that calls for it. Installed as an agent pack, it reaches the agent's context, so the trigger is read as a rule rather than only as a catalog entry.

---

## The Document Lifecycle

This suite encodes a disciplined document state machine for AI-assisted engineering:

```
┌──────────────┐     ┌──────────────┐     ┌─────────────────────┐     ┌──────────────────┐
│   RESEARCH   │ ──> │  DESIGN DOC  │ ──> │ IMPLEMENTATION PLAN │ ──> │ TASK CHECKLIST & │
│ (Exploration)│     │  (Decisions) │     │     (Grounding)     │     │   VERIFICATION   │
└──────────────┘     └──────────────┘     └─────────────────────┘     └──────────────────┘
                            │
                            ▼
                     ┌──────────────┐
                     │   ROADMAP    │ (Cross-design routing & high-level altitude)
                     └──────────────┘
```

Three roles fill the boxes after research, and the split is deliberate: the expensive **designer** writes the design doc and only *seeds* the plan with what the design work surfaced; once the design is accepted, the mid-tier **planner** reads the tree and completes the plan; the cheap **implementer** builds from that plan alone. Between the accepted design and the completed plan there is a stage of its own — the seed — and nothing is built from it.

1. **Explore (`/research`, `/brainstorming`, `/user-stories`):** Survey constraints, map edge cases, and evaluate options before committing to code.
2. **Decide (`/design-doc`):** The designer captures architecture with explicit, machine-readable Open Questions and a decision ledger, and seeds the plan beside it with whatever surfaced. Design-only is a complete instruction.
3. **Prioritize (`/roadmap`):** Order unfinished work and explain why one effort precedes another. Source documents own their stage, next step, dependencies, and questions; the roadmap links them without copying state. Descriptive links and short annotations remain useful without Vantage's badges.
4. **Plan (`/implementation-plan`):** Once the design is accepted, the planner grounds it in task checklists tied directly to current repository paths, written against a stamped commit. Until then the file is a seed and is never built from.
5. **Graduate (`/system-doc`):** Transition completed designs into permanent system references with freshness tracking.

---

## Enhanced by Vantage

While `matt-craft` skills work in any Markdown-compatible environment, they are designed to pair with [Vantage](https://github.com/mschulkind-oss/vantage):

- **Invisible in Standard Markdown:** Skills embed review directives and decision metadata using standard HTML comments (e.g. `<!-- vantage: question id=... leaning="..." -->`). On GitHub, VS Code, or standard Markdown viewers, these are completely invisible—your documents stay clean and readable.
- **Interactive in Vantage:** When opened with Vantage, those hidden comments are parsed into interactive decision widgets, live status badges, and review threads without leaving your local terminal flow.
- **Mechanical Link & Quality Verification:** The [`vantage-docs`](skills/vantage-docs/SKILL.md) skill and `uvx vantage-check` cover broken relative links and frontmatter validity before you commit. Term definitions still require author review.

---

## Installation & Compatibility

These skills are plain Markdown prompt templates and work with any coding agent, model, or harness that supports skills.

### With yolo-jail

Add `matt-craft` to the `packs` array in your host's user config at `~/.config/yolo-jail/config.jsonc`, alongside your existing agent packs:

```jsonc
{
  "packs": [
    "claude",
    "git+https://github.com/mschulkind-oss/matt-craft"
  ]
}
```

Keep your existing entries; `claude` is an example agent pack. Packs belong in the user config, not the workspace config. Restart your jail to make the skills available to your configured agents. See [yolo-jail](https://github.com/mschulkind-oss/yolo-jail) for setup details.

### As a Claude Code Plugin

Register the GitHub-hosted marketplace (a catalog of installable plugins), then install the plugin:

```bash
claude plugin marketplace add mschulkind-oss/matt-craft
claude plugin install matt-craft@matt-craft
```

Once installed, invoke a skill as `/matt-craft:design-doc` (or select it from Claude Code's skill list).

### With Other Agents and Sandboxes

The repository layout follows standard agent skill conventions:
- Each skill lives in `skills/<name>/SKILL.md` with YAML frontmatter triggers (`description: Use when...`).
- Fully compatible with tools and container sandboxes that consume Git-based skill packs.

---

## Development & Verification

Edit public skills directly in this repository and commit them with a description
of the actual change. Publication pushes those existing commits; it does not copy
from another authoring tree or create commits during deployment.

Skills in this repository are verified with:

```bash
just done
```

- `just test` validates YAML frontmatter, `Use when` triggers, local references,
  status-script behavior, and copyable question examples (requires Python 3).
- `just check` runs `uvx vantage-check` across README and skill bodies.

Planning guidance names Vantage 0.8.0 explicitly. An older checker cannot verify
that notation; never delete valid directives or change the human-owned `target`
just to satisfy it. See [checker selection](skills/vantage-docs/SKILL.md#getting-the-binary).
The example test checks question directives and title shape statically,
then checks extracted specimens as real Markdown with `uvx vantage-check@0.8.0`,
and fails, never skips, on a checker older than 0.8.0. To test with another build, run:

```bash
VANTAGE_CHECK=/path/to/vantage-check python3 tests/question-examples.test.py
```

The shipped style-guide snapshot is `uvx vantage-check@0.8.0 style-guide` output, first line included. Regenerate it only from a published release.

---

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE) for details.
