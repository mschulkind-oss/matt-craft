---
title: "matt-craft Charter"
status: accepted
stage: CURRENT
updated: 2026-12-13
tags: [charter, philosophy, architecture, observability, skills]
summary: "Defines matt-craft's scope, working model, four areas of focus, and boundaries: an opinionated toolkit for engineers who steer agent-assisted software through design, invariants, mechanical verification, and runtime visibility."
vantage:
  status-chip: true
---

# matt-craft Charter

> **Build for human understanding, and the agents will follow.**

`matt-craft` is an opinionated toolkit for engineers and teams working with coding agents at the level of **architecture, invariants, test strategy, and runtime behavior** rather than line-by-line source editing.

Coding agents are a force multiplier: what comes out scales directly with the clarity of what goes in. Clear problem framing, explicit trade-offs, testable invariants, and honest feedback loops turn an agent into real leverage; vague intent produces vague software faster. `matt-craft` collects skills, principles, and worked examples that help engineers supply that clarity through durable documents, mechanical verification, and clear runtime visibility.

---

## The Working Model

When an engineer stops reading every line of generated code, human attention shifts to three parts of a closed loop:

1. **Written design and decisions** — what the system is supposed to do, which trade-offs were chosen, and which questions are still open, stated at the right level of specificity for each stage.
2. **Closed-loop validation** — fast, mechanical ways for the agent to check its own work (compilers, schemas, linters, consumer-interface tests, and verification gates) informed by the repo's docs and principles, so it can iterate around the loop and catch drift before a human steps in.
3. **Observable runtime behavior** — what the running system is actually doing, where it is slow or failing, and whether its checks are telling the truth.

The loop is the point: every skill in `matt-craft` supplies the right level of specificity at its stage — enough structure for an agent to validate its work and go around the loop cleanly, while keeping the human in control without needing to read source code for every change.

---

## Four Areas of Focus

`matt-craft` covers four connected areas. For the current inventory of skills and references, see [`README.md`](../README.md) and [the document and architecture lifecycle](reference/document-lifecycle.md).

### 1. Design & Decisions

Keep architectural thinking durable, reviewable, and aligned with the system as it evolves instead of letting decisions rot in chat history.

- **Natural structure, like Markdown:** The document lifecycle moves from exploration and architectural decisions (with explicit open questions and decision ledgers) through grounded build plans, prioritization, and evergreen system references. Like Markdown itself, it has enough structure to be checked mechanically and followed reliably by agents, while still reading like the plain documents an engineer would write for another person anyway.
- **Data lives where it belongs:** Tracked repository documents belong to the repository and its readers, not to optional orchestrators or issue trackers around it — external tools keep their own IDs, queues, and markers in their own stores rather than leaking them into tracked Markdown.
- **Keeping documents current:** Freshness checks, shelf hygiene, and recovery workflows that catch stale docs and realign them as the system evolves.
- **Plain, scannable prose:** Writing that a human can review quickly and an agent can read without ambiguity.
- **Sharp test:** Can a human — or a cold model — reason about the system's architecture and invariants without reading source code, and trust that the documents have not drifted from reality?

### 2. Runtime Visibility

Working without reading source code requires deeper, cleaner visibility into running systems than teams usually had time to build by hand. Because agents make building observability surfaces cheap, rich low-noise telemetry becomes ordinary work rather than a luxury.

- **Surfaces that match the mental model:** Keep the architecture simple enough to hold in your head, and ship every mechanism that can stall, queue, retry, cache, or refuse alongside an inspection surface that speaks in those same concepts — so what you see at runtime maps directly back onto how you understand the system.
- **Rich, low-noise signal:** Structured logs, performance telemetry and on-alarm deep probes, parallel or interleaved event timelines, live dashboards, and dev/admin inspection commands (`status`, `doctor`, `explain`) — as much real data as helps an operator diagnose behavior, without burying them in noise.
- **Truthful observable state:** Never collapse "not observed" into "healthy" or let a green badge outlive its evidence.
- **Human-operable automation and consumer-level tests:** Agents operate through the same documented interfaces a human can inspect and repair, and tests exercise real boundaries rather than internal mocks.
- **Sharp test:** When this system misbehaves or runs slowly, can the operator see *why* from its own outputs and inspection surfaces, without attaching a debugger or reading source?

### 3. Agent-Friendly Stacks & Feedback Loops

Choose languages, libraries, linters, and local dev loops for **agent reliability and fast mechanical verification**, not only human code-editing ergonomics.

- **Strict, fast feedback:** Compiled languages with strong type systems, race detectors, and zero-ceremony formatting (such as Go and Rust where they fit), paired with strict linters and fast targeted test suites.
- **Live-reloading dev loops:** Single-command local dev workflows (such as `just dev` with live reload) so visual, web, and service feedback is immediate for both the human and the agent.
- **Worked examples, not prescriptions:** Curated stack, library, and toolchain picks (for example, specific Go or Rust libraries and live-reload setups) with one-line rationales and review dates — offered as concrete reference examples of the principles, not a mandated stack.

### 4. Decision Boundaries & Verification

Encode engineering taste, failure handling, and decision authority once so the human spends attention only on real decisions.

- **Mechanical enforcement over promises:** When a failure happens twice, remove the decision point with a type, schema, hook, or gate rather than a louder prose reminder.
- **Authority, not approval:** Separate work into *mechanical* (policy + facts decide automatically), *delegated* (agent acts within bounds and records evidence), and *owner-only* (irreversible loss, external commitment, spending, or genuine value trade-offs). Never ask a human to rubber-stamp a command an agent already decided, and never let an actor judge its own work.
- **Two-loop improvement:** Instance loops fix today's item; meta-loops inspect recurring failure shapes across runs and change the structure so the bug class cannot recur.

---

## Stateless Repository

`matt-craft` ships plain Git-tracked Markdown skills, briefings, and verification tests with no runtime store, daemon, or target-repository sidecars. Copies installed by agent harnesses or pack managers are purely derived.

---

## What Stays Out of `matt-craft`

A charter is only useful if it says no. `matt-craft` owns **the craft of steering software at the design, invariant, and runtime-visibility level** — skills, principles, workflows, and worked examples. It does **not** own runtime enforcement, execution infrastructure, or a personal software directory. Each neighboring need below works with mainstream tools as well as companion tools by the same author:

| Concern | Belongs here? | Where it belongs (examples) |
| :--- | :--- | :--- |
| Document lifecycle, prose style, mental models | **Yes** | `matt-craft` |
| Engineering principles, visibility patterns, worked stack examples | **Yes** | `matt-craft` |
| Interactive Markdown rendering and review UI | No | Document viewers such as GitHub, VS Code, or companion tool [Vantage](https://github.com/mschulkind-oss/vantage) |
| CLI contract design, `--help`, exit codes, JSON schemas | No | CLI contract checkers such as companion tool [Goldfish](https://github.com/mschulkind-oss/goldfish) |
| Agent sandboxing, mounts, live skill/binary delivery | No | Confinement runtimes such as Dev Containers, Docker/Podman, or companion tool [yolo-jail](https://github.com/mschulkind-oss/yolo-jail) |
| Autonomous work-item queues, isolated runs, gates, and steering loops | No | Execution orchestrators such as CI runners or companion tool [tillr](https://github.com/mschulkind-oss/tillr) |
| Cross-boundary ticket routing, dependency DAGs, and external trust gates | No | Coordination and issue trackers such as GitHub Issues, Linear, or companion tool [Flapboard](https://github.com/mschulkind-oss/flapboard) |
| Personal credentials, private notes, or org-specific release bindings | No | Private user or organization config |

---

## How `matt-craft` Evolves

- Every new skill or principle card must serve at least one of the four areas above and help an engineer maintain clear control through design, mechanical checks, and runtime observation.
- Patterns proven in specific tools or projects graduate into `matt-craft` only after they are stripped of tool-specific wiring and stated in generic, portable terms.
- See [the document and architecture lifecycle](reference/document-lifecycle.md) for the detailed mechanics of the document workflow.
