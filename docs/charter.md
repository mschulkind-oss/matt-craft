---
title: "matt-craft Charter — Engineer Above the Code"
status: accepted
stage: CURRENT
updated: 2026-12-13
tags: [charter, philosophy, architecture, observability, skills]
summary: "Defines matt-craft's scope, thesis, four pillars, and boundaries: an opinionated toolkit for experienced engineers who steer systems through architecture, invariants, and runtime visibility rather than line-by-line code review."
vantage:
  status-chip: true
---

# matt-craft Charter — Engineer Above the Code

> **Build for human understanding, and the agents will follow.**

Most strong engineers approach coding agents as faster hands: they still read every diff, debate class and function structure, and choose languages for human code-reading comfort.

`matt-craft` takes the opposite bet: **stop reading source code, and raise the bar on everything above it.**

Two engineers handed the exact same models and agent tools get wildly different outcomes. The multiplier is still the engineer's judgment — architecture, trade-offs, invariants, algorithmic scaling, test strategy, and operational taste. `matt-craft` is an opinionated toolkit for experienced engineers who want to channel that judgment into the levers that actually scale with agents, instead of capping themselves at the speed of line-by-line code review.

---

## The Operating Boundary

Every decision in `matt-craft` starts from one line:

- **Below the line (agents, compilers, and mechanical gates):** Language and library choices optimized for the agent and the runtime rather than human prose-reading; classes, functions, internal refactors, and plumbing; strict types, schemas, property tests, and independent verification gates that catch agent drift mechanically.
- **Above the line (the human):** System architecture, boundaries, trade-offs, algorithmic scaling, test strategy, authority rules, and **direct visibility into what the running system is actually doing**.

If you put blinders on the code, documents alone are not enough to stay in control. You need two windows that never require opening a source file:

1. **Legible intent** — what the system is supposed to be, why each trade-off was made, and what is still unsettled.
2. **Legible reality** — what the running system is actually doing, how concurrent work interleaves, and where it is stalling or failing.

---

## The Four Pillars

`matt-craft` covers four connected areas of craft. Some are already shipped as skills; others are active growth areas under this charter.

### 1. Legible Intent *(shipped)*

Keep the human's mental model sharp and durable instead of letting decisions rot in chat history.

- **Document lifecycle:** Exploration (`research`, `brainstorming`, `user-stories`), architectural decisions with explicit open questions (`design-doc`), cross-design sequencing (`roadmap`), grounded build hand-offs (`implementation-plan`), evergreen references (`system-doc`, `doc-constellation`), shelf hygiene (`doc-janitor`), and brownfield recovery (`architecture-realignment`).
- **Plain, scannable prose:** Writing that a human can review quickly and an agent can read without ambiguity (`prose-style`, `vantage-docs`).
- **Sharp test:** Can a human — or a cold model — reason about the system's architecture and invariants without opening a source file?

### 2. Legible Reality *(partly shipped; active growth area)*

If you do not read the code, you need deeper visibility into the running system than traditional engineering teams usually bother to build.

- **Ship the window with the mechanism:** Every behavior that can stall, queue, retry, cache, or refuse ships alongside the admin, dev, or inspection surface that shows it working and failing (`visibility-with-behavior`).
- **Parallel timelines and event interleaving:** Seeing *how* and *why* concurrent work overlaps, queues, or contends — parallel timelines, trace waterfalls, and state-transition histories — used to be rationed for authoring cost. With agents, building bespoke performance and concurrency visualizers is cheap enough to be ordinary work, and it is the fastest way to understand scaling and race behavior without reading code.
- **Truthful observable state:** Never collapse "not observed" into "healthy" or let a green badge outlive its evidence (`truthful-observable-state`).
- **Human-operable automation and consumer-level tests:** Agents operate through the same documented interfaces a human can inspect and repair (`human-operable-automation`), and tests exercise real boundaries rather than internal mocks (`tests-use-consumer-interfaces`).
- **Sharp test:** When this system misbehaves or runs slowly, can the operator see *why* — including how concurrent events interleaved — without attaching a debugger or reading source?

### 3. Agent-First Stack & Feedback Loops *(planned)*

Choose languages, libraries, linters, and local dev loops for **agent reliability and fast mechanical verification**, not human code-editing ergonomics.

- **Strict, fast feedback:** Compiled languages with strong type systems, race detectors, and zero-ceremony formatting (such as Go and Rust where they fit), paired with strict linters and fast targeted test suites.
- **Live-reloading dev loops:** Single-command local dev workflows (such as `just dev` with live reload) so visual, web, and service feedback is immediate for both the human and the agent.
- **Worked examples, not prescriptions:** Curated stack, library, and toolchain picks (for example, specific Go or Rust libraries and live-reload setups) with one-line rationales and review dates — offered as concrete reference examples of the principles, not a mandated stack.

### 4. Judgment & Decision Boundaries *(partly shipped; active growth area)*

Encode engineering taste, failure handling, and decision authority once so the human spends attention only on real decisions.

- **Mechanical enforcement over promises:** When a failure happens twice, remove the decision point with a type, schema, hook, or gate rather than a louder prose reminder (`principle-zero`, `practices-now-mandatory`).
- **Authority, not approval:** Separate work into *mechanical* (policy + facts decide automatically), *delegated* (agent acts within bounds and records evidence), and *owner-only* (irreversible loss, external commitment, spending, or genuine value trade-offs). Never ask a human to rubber-stamp a command an agent already decided.
- **Two-loop improvement:** Instance loops fix today's item; meta-loops inspect recurring failure shapes and change the structure so the bug class cannot recur.

---

## What Stays Out of `matt-craft`

A charter is only useful if it says no. `matt-craft` owns **the craft of steering software above the code** — skills, principles, workflows, and reference patterns. It does **not** own runtime enforcement or execution infrastructure:

| Concern | Belongs here? | Where it belongs |
| :--- | :--- | :--- |
| Document lifecycle, prose style, mental models | **Yes** | `matt-craft` |
| Engineering principles, visibility/timeline patterns, agent-first stack defaults | **Yes** | `matt-craft` |
| Interactive Markdown rendering and review UI | No | A document viewer such as [Vantage](https://github.com/mschulkind-oss/vantage) |
| CLI contract design, `--help`, exit codes, JSON schemas | No | A CLI design spec and checker such as [Goldfish](https://github.com/mschulkind-oss/goldfish) |
| Agent sandboxing, mounts, live skill/binary delivery | No | A confinement runtime such as [yolo-jail](https://github.com/mschulkind-oss/yolo-jail) |
| Autonomous task queues, worktrees, gates, and landing loops | No | An execution orchestrator |
| Cross-agent messaging, ticket routing, and external trust gates | No | A coordination tool |
| Personal credentials, private notes, or org-specific release bindings | No | Private user or organization config |

---

## How `matt-craft` Evolves

- Every new skill or principle card must serve at least one of the four pillars above and pass the operating-boundary test: does it help an engineer keep tighter control *above* the code without dragging them back into reading diffs?
- Patterns proven in specific tools or projects graduate into `matt-craft` only after they are stripped of tool-specific wiring and stated in generic, portable terms.
- See [the document and architecture lifecycle](reference/document-lifecycle.md) for the detailed mechanics of the shipped document skills.
