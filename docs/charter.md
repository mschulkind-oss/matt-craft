---
title: "matt-craft Charter"
status: draft
stage: DESIGN
updated: 2026-12-13
tags: [charter, philosophy, architecture, observability, skills]
summary: "Defines matt-craft's scope, working model, four areas of focus, and boundaries: an opinionated toolkit for engineers who steer agent-assisted software through design, invariants, mechanical verification, and runtime visibility."
vantage:
  status-chip: true
---

# matt-craft Charter

> **Build for human understanding, and the agents will follow.**

`matt-craft` is an opinionated toolkit for engineers working with coding agents at the level of **architecture, invariants, test strategy, and runtime behavior** rather than line-by-line source editing.

Coding agents are a force multiplier: what comes out scales directly with the clarity of what goes in. Clear problem framing, explicit trade-offs, testable invariants, and honest feedback loops turn an agent into real leverage; vague intent produces vague software faster. `matt-craft` collects skills, principles, and worked examples that help engineers supply that clarity through durable documents, mechanical verification, and clear runtime visibility.

---

## The Working Model

When an engineer stops reading every line of generated code, human attention shifts to three parts of a closed loop:

1. **Written design and decisions** — what the system is supposed to do, which trade-offs were chosen, and which questions are still open, stated at the right level of specificity for each stage.
2. **Closed-loop validation** — fast, mechanical ways for the agent to check its own work (compilers, schemas, linters, consumer-interface tests, and verification gates) informed by the repo's docs and principles, so it can iterate around the loop and catch drift before a human steps in.
3. **Observable runtime behavior** — what the running system is actually doing, where it is slow or failing, and whether its checks are telling the truth.

The loop is the point: every skill in `matt-craft` supplies the right level of specificity at its stage — enough structure for an agent to validate its work and go around the loop cleanly, while keeping the human in control without needing to open source files for every change.

---

## Four Areas of Focus

`matt-craft` covers four connected areas. Some are already shipped as skills; others are active growth areas under this charter.

### 1. Design & Decisions *(shipped)*

Keep architectural thinking durable and reviewable instead of letting decisions rot in chat history.

- **Document lifecycle:** Exploration (`research`, `brainstorming`, `user-stories`), architectural decisions with explicit open questions (`design-doc`), cross-design sequencing (`roadmap`), grounded build hand-offs (`implementation-plan`), evergreen references (`system-doc`, `doc-constellation`), shelf hygiene (`doc-janitor`), and brownfield recovery (`architecture-realignment`).
- **Plain, scannable prose:** Writing that a human can review quickly and an agent can read without ambiguity (`prose-style`, `vantage-docs`).
- **Sharp test:** Can a human — or a cold model — reason about the system's architecture and invariants without opening a source file?

### 2. Runtime Visibility *(partly shipped; active growth area)*

Working without reading source code requires deeper, cleaner visibility into running systems than teams usually had time to build by hand. Because agents make building observability surfaces cheap, rich low-noise telemetry becomes ordinary work rather than a luxury.

- **Ship the window with the mechanism:** Every behavior that can stall, queue, retry, cache, or refuse ships alongside the inspection surface that shows it working and failing (`visibility-with-behavior`).
- **Rich, low-noise signal:** Structured logs, performance telemetry and on-alarm deep probes, parallel or interleaved event timelines, live dashboards, and dev/admin inspection commands (`status`, `doctor`, `explain`) — as much real data as helps an operator diagnose behavior, without burying them in noise (`runtime-evidence-is-human-reviewable`).
- **Truthful observable state:** Never collapse "not observed" into "healthy" or let a green badge outlive its evidence (`truthful-observable-state`).
- **Human-operable automation and consumer-level tests:** Agents operate through the same documented interfaces a human can inspect and repair (`human-operable-automation`), and tests exercise real boundaries rather than internal mocks (`tests-use-consumer-interfaces`).
- **Sharp test:** When this system misbehaves or runs slowly, can the operator see *why* from its own outputs and inspection surfaces, without attaching a debugger or reading source?

### 3. Agent-Friendly Stacks & Feedback Loops *(planned)*

Choose languages, libraries, linters, and local dev loops for **agent reliability and fast mechanical verification**, not only human code-editing ergonomics.

- **Strict, fast feedback:** Compiled languages with strong type systems, race detectors, and zero-ceremony formatting (such as Go and Rust where they fit), paired with strict linters and fast targeted test suites.
- **Live-reloading dev loops:** Single-command local dev workflows (such as `just dev` with live reload) so visual, web, and service feedback is immediate for both the human and the agent.
- **Worked examples, not prescriptions:** Curated stack, library, and toolchain picks (for example, specific Go or Rust libraries and live-reload setups) with one-line rationales and review dates — offered as concrete reference examples of the principles, not a mandated stack.

### 4. Decision Boundaries & Verification *(partly shipped; active growth area)*

Encode engineering taste, failure handling, and decision authority once so the human spends attention only on real decisions.

- **Mechanical enforcement over promises:** When a failure happens twice, remove the decision point with a type, schema, hook, or gate rather than a louder prose reminder (`principle-zero`, `practices-now-mandatory`).
- **Authority, not approval:** Separate work into *mechanical* (policy + facts decide automatically), *delegated* (agent acts within bounds and records evidence), and *owner-only* (irreversible loss, external commitment, spending, or genuine value trade-offs). Never ask a human to rubber-stamp a command an agent already decided (`authority-not-approval`, `scoped-autonomy`).
- **Two-loop improvement:** Instance loops fix today's item; meta-loops inspect recurring failure shapes across runs and change the structure so the bug class cannot recur (`two-loop-improvement`).

---

## What Stays Out of `matt-craft`

A charter is only useful if it says no. `matt-craft` owns **the craft of steering software at the design, invariant, and runtime-visibility level** — skills, principles, workflows, and worked examples. It does **not** own runtime enforcement or execution infrastructure:

| Concern | Belongs here? | Where it belongs |
| :--- | :--- | :--- |
| Document lifecycle, prose style, mental models | **Yes** | `matt-craft` |
| Engineering principles, visibility patterns, worked stack examples | **Yes** | `matt-craft` |
| Interactive Markdown rendering and review UI | No | A document viewer such as [Vantage](https://github.com/mschulkind-oss/vantage) |
| CLI contract design, `--help`, exit codes, JSON schemas | No | A CLI design spec and checker such as [Goldfish](https://github.com/mschulkind-oss/goldfish) |
| Agent sandboxing, mounts, live skill/binary delivery | No | A confinement runtime such as [yolo-jail](https://github.com/mschulkind-oss/yolo-jail) |
| Autonomous task queues, worktrees, gates, and landing loops | No | An execution orchestrator |
| Cross-agent messaging, ticket routing, and external trust gates | No | A coordination tool |
| Personal credentials, private notes, or org-specific release bindings | No | Private user or organization config |

---

## How `matt-craft` Evolves

- Every new skill or principle card must serve at least one of the four areas above and help an engineer maintain clear control through design, mechanical checks, and runtime observation.
- Patterns proven in specific tools or projects graduate into `matt-craft` only after they are stripped of tool-specific wiring and stated in generic, portable terms.
- See [the document and architecture lifecycle](reference/document-lifecycle.md) for the detailed mechanics of the shipped document skills.
