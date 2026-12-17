---
name: design-doc
description: Use when designing or revising a feature, system, or architecture that needs settled decisions.
---

# Design Docs

Write and maintain the document that captures a design being worked out together: what the thing is, how it's shaped, what it costs, and — most importantly — which decisions are still open and need the user's ruling. 

The doc serves two readers in sequence: the user *now*, deliberating the design and answering open questions in place; and anyone *later*, reading a settled record of what was decided and why. Once the design is actually built, that later reader is better served by a **`system-doc`** — and this doc graduates into one.

**Both readers are deciding, and what they are deciding is architecture** — the shape, the trade-offs, the things that will be expensive to change later. What gets built, in which file, in what order is a different document for a different reader: the companion seed below. Keeping the two apart is what stops this doc from becoming a feature list.

**The objective is a document that is currently true and quickly readable** — not one that has lost nothing. Those two come apart the moment a question gets answered, and when they do, true-and-readable wins. Preserving the *decision* serves both readers; preserving the *deliberation* that produced it serves neither, and costs the next reader the time it takes to work out which of the four leanings on the page is the live one. Every rule below about compacting, overturning, and retracting is that one trade applied somewhere specific.

The **`design-doc`** skill owns the question scaffold, emoji legend, answering protocol, and compaction. **`vantage-docs`**, *Open Questions & Decision Ledgers*, owns directive syntax and checks; **`roadmap`**, *Vantage integration*, owns planning-tool behavior and routing. With several roadmaps, pass `vantage-check index --roadmap <path>` to choose the one *Needs you* follows; no other section depends on it.

## Pre-handoff checklist

Before handing off any drafted or revised design doc, verify all five items:

1. **Walkthrough + lettered options on every open `💬` question.** Each open question has the 4-beat setup story (who/what they have, what they run, what happens today, why that leaves a choice), lettered indented options (`**A — ...**`, `**B — ...**`) stating what the person sees, and a matching `leaning="A (...) — ..."` in both the `<!-- vantage: question ... -->` directive and `_Leaning:_` ([details](#write-the-question-as-a-walkthrough)). Never ship bare one-line OQs.
2. **Claim or question titles and honest header.** The title and section headings state concrete claims or questions; frontmatter `status`, stage prose, and **Needs your ruling** match the code and the live questions in the file.
3. **Pure vs. effectful split and one-writer rules.** Everywhere the design mutates state, name the pure decision separately from the effectful shell and state which single component owns each write ([Completeness](#completeness--altitude-is-not-permission-to-leave-holes)).
4. **"What done looks like" is explicit.** Acceptance criteria, failure modes, and invariants are concrete enough that an implementer does not have to guess behavior.
5. **Run `vantage-check index` without `--roadmap` first.** In a Vantage repo, run bare `vantage-check index` before handing off so shadowed root `ROADMAP.md` files, unrouted docs under *Not on a roadmap*, and missing `.vantage.toml` `[planning.stages]` surface immediately (pass `--roadmap <path>` only when intentionally selecting among multiple roadmaps).

## The three roles — and which one writes what

The split follows what each role is worth paying for. Name the roles, never the models: which model fills each is configuration, and it changes between sessions.

| Role | Cost | Owns | Does not |
| :--- | :--- | :--- | :--- |
| **Designer** | Expensive — judgement, deep context | This doc: the shape, the trade-offs, the open questions. The **seed** of the plan. | Survey the tree for the plan's sake; write the map, the reuse, the traps, or the tests. |
| **Planner** | Mid-tier — cheap to run, reads the tree fast | The completed **`implementation-plan`**, written against the tree once this doc is accepted. | Re-open a ruling, or change behavior. |
| **Implementer** | Cheap — executes well, must not diagnose | The code, from the completed plan alone. | Read this doc, build from a seed, guess. |

*(Designer, planner and implementer are coined here: role names for the three stages of the document lifecycle, not job titles and not model names.)*

Two rules follow, and they are the point of the split:

- **The designer's only plan work is the seed** — what the design work surfaced on its own, nothing it had to go looking for. Digging through the tree to fill a plan is the planner's job: later, at the tree's current commit, by a model cheap to run and not required to hold the whole design.
- **A design-only instruction is legal and common.** "Don't write the implementation doc, just the design doc" means: write this doc, park whatever surfaced in the seed, and stop. Nothing more is owed until the design is accepted.

The gate between the roles is this doc's own `status: accepted` with no question left open, including 🔒 blocked ones. The seed is [below](#the-companion-seed--where-the-material-you-dont-want-goes); **`implementation-plan`** owns what happens at the gate.

## Default Behavior (When run by itself or on an existing doc)

There are four operations on a design doc and they are different jobs: **drafting** an initial design, **iterating on reviews** as feedback arrives, **compacting** it as rulings land, and **auditing** its claims against the tree. Drafting and review iteration need prompts; compaction and auditing can run autonomously.

If this skill is invoked without specific drafting instructions (e.g. `/design-doc` or "run design-doc on docs/design/foo.md"), the default action is to **compact, audit, and verify the header of the design doc**:

1. **Audit Open Questions:** Scan the doc for active questions (`💬`), answered questions (`✅`), and the Decision Ledger. An answered question still sitting in question form is a miss against [the compaction rule](#compaction-fires-on-answering-not-on-a-threshold), not a normal state — fix it here.
2. **Execute Compaction:** For all settled/answered questions, fold the ruling into the normative body text (§X) and compact the verbose question block into the **Decision Ledger** table.
3. **Audit the claims:** Run [the audit pass](#the-audit-pass--overturn-dont-annotate) over everything the doc asserts about the tree. Skippable only when the doc was written this session against code that has not moved since.
4. **Verify the header against the tree, not against itself.** The frontmatter stage, its supporting prose, and the **Needs your ruling** line are claims like any other, and these are the header claims nobody re-checks. One repo's sweep found ~20 status lines false against the code in both directions; a later census of the same tree found three docs claiming *ALL PHASES SHIPPED* / *EXECUTED* / *SHIPPED IN FULL* while carrying live `💬` questions, one of them stating in its own body that a doc with a live question cannot graduate. **Re-spelling what the line says is what produced that drift.** Check the state against the code (no script can do this), and check **Needs your ruling** against the questions actually left in the file. In a repository with Vantage, the count of record is the question directives (`question`, or the deprecated `oq`): `vantage-check index --format json` lists each document's questions with their state (the text output lists only its sections' entries), and those are the counts the badges and the planning page show. [`references/status-lines.sh`](references/status-lines.sh) checks only the prose conventions Vantage never reads: the ruling line, the `MEASURED:` clause, and `CURRENT` without a date. It counts questions by their emoji, so it misses a question written without one and counts one that has no directive.
5. **Verify frontmatter status:** the second axis, in Vantage's closed set — `accepted` once zero unanswered questions remain, including 🔒 blocked ones, `in-review` or `draft` while any is open. See [the two axes](#frontmatter-is-a-second-axis-not-a-second-spelling).
6. **Name the graduation candidates.** A `BUILT` doc with no question left in question form (no 💬, no 🔒, every ✅ compacted) is ready for **`system-doc`** — [reaching built is the whole cue](#graduation-is-the-cue-and-there-is-no-second-one). List them by name; a candidate nobody names sits.
7. **Surface Live Decisions:** Report remaining `💬` questions needing user attention — only filed, routed ones (see [Phase 1](#phase-1-open-questions-deliberation): a question that is not filed does not exist). In a repository with Vantage, run `vantage-check index` and report this doc's routed entries under *Needs you* (open questions, and ✅ ones awaiting compaction) and *Stage conflict*. Entries under *Not on a roadmap* are filing defects: route or remove those questions in this pass instead of reporting them as further questions for the user. Add nothing of your own to the list — a decision you noticed but did not file is not reported, in any wording. The user can answer all of them from the planning page (`g p`, at `/.vantage/planning`), where **Copy answers** hands every answer back in one trip.

## When to use this skill

- "Write me a doc about this idea I've been considering"
- "Write up this feature" / "capture what we just discussed"
- "Here are review comments on this design doc" / "update the doc based on my feedback"
- "Iterate on this design" / revising a design doc without conversational rot
- "Compact this design doc" / "Clean up the OQs" / `/design-doc` standalone
- Any substantive design conversation that should end in a durable document

Not this skill:

- A design that is **built and merged** → `system-doc`: the doc graduates out of the planning tree into an evergreen reference of the system as built, and this one is deleted
- Persona-driven workflow narratives → `user-stories` (same Open Questions format, different body)
- The build hand-off — file map, what to reuse, traps, build order → `implementation-plan`. This doc **seeds** it ([below](#the-companion-seed--where-the-material-you-dont-want-goes)); a separate planner completes it against the tree once the design is accepted
- Task checklists and work queues → `roadmap.md` or `docs/tasks/`; a design doc *links* to them, it never contains them
- Cumulative research/domain knowledge → `docs/research/` domain docs

## Altitude — the rule that shapes everything

Write at the level of **systems, components, and algorithms** — the things the user needs to check against their mental model. Never at the level of a line-by-line implementation plan.

In scope: named components and their responsibilities; ownership and one-writer rules; data models; state machines, protocols, and message shapes; algorithms with their parameters and update rules; invariants; conflict and failure modes; what each alternative costs; sequencing.

Out of scope: per-file edit plans, function-by-function changes, code diffs — that material has its own home in an **`implementation-plan`**, seeded from the start of the design ([below](#the-companion-seed--where-the-material-you-dont-want-goes)) so there is somewhere to put it the moment it comes up. **Code is cited as evidence, not specified as work** — `file.go:123` references proving a claim about what exists are good; schema/config/CLI-surface sketches are good; implementations are not. Implementation-level material does not get a fenced section here as a compromise; it goes in the seed, which is what the seed is for.

Altitude is a ceiling, not an alibi. *Completeness* below is the floor.

## Completeness — altitude is not permission to leave holes

Altitude decides how high the doc flies; this decides that nothing is missing at that height. The two only look opposed. The rule that reconciles them: **specify behavior exhaustively, mechanism minimally.** Where the
design mutates state, name the pure decision and the effectful shell separately — a design that
interleaves them has left the split to the implementer — see **`engineering-principles`**,
`pure-planning-separate-effects`.

**A hole is not the implementer's to close.** A gap that takes investigation is design work: close it here, or make it the source's `next` action. It is never handed onward to the agent that builds from the plan — above all, unsettled concurrency and ordering, where a cheaper implementer produces a plausible guess that compiles and behaves differently than intended.

Write for an implementer who is a strong builder and a weak guesser — assume the doc will be handed to someone with less context and less appetite for reconstructing your intent than you had writing it. They do not need your code, your file paths, or your line numbers; they need your decisions. You are an expert PM writing for an excellent engineer: hand over every judgement call that has a right answer, and none of the ones that don't.

The dividing line, applied per claim: **could a reasonable implementer choose differently and still satisfy every behavior the doc states?** If yes it is theirs — data structures, decomposition, which file it lands in. If a different choice yields a system that *behaves* differently, it is yours, and a doc that doesn't say it is incomplete.

The failure this prevents is a quiet one. A hole does not produce a question or a stuck build; it produces a plausible guess, and the guess compiles, passes, and does something other than what the design intended. It surfaces later, as behavior nobody chose.

### The holes, by name

Walk these before handing the doc off. Each is a question the implementer must answer to write the code, and each one left unanswered gets answered anyway — by them, silently.

- **Degenerate inputs.** Zero, one, many, empty, absent, duplicate, oversized. If a list can be empty, the doc says what an empty one does.
- **A failure path for every happy path.** Each step that can fail says what happens when it does — retried (how many times, what backoff), abandoned, degraded to a named fallback, or left half-applied — and who finds out.
- **Concurrency and ordering.** Two at once; out of order; a second arriving while the first is in flight. Say serialized, idempotent, or last-writer-wins — or say concurrency cannot arise here, and why.
- **Defaults, with units.** Every knob names its default and its unit. "Configurable" with no default is a hole; `timeout: 5` with no unit is a smaller one.
- **The trigger, precisely.** On every write, on a 30s timer, on demand, once at startup. "Periodically" is not a trigger.
- **State that already exists.** What happens to the rows, files, and sessions already out there on the day this ships: migrated, ignored, or rejected.
- **One writer, named.** For each piece of state, who may write it — and if two components can, who wins.
- **Forbidden behavior.** What the thing must never do where a reasonable implementation might: never block the caller, never write outside the cache dir, never retry a non-idempotent call.
- **What done looks like.** The observable outcomes that mean it was built as designed — behavior a human could check, not test names and not coverage numbers. Name the evidence an operator will read: the status verb, the metric, the log line that ships with the behavior — see **`engineering-principles`**, `visibility-with-behavior` and `truthful-observable-state`.

### The gap test

Reread the finished doc as the implementer rather than the author. Every question you would have to answer to write the code must be in exactly one of three states:

1. **Answered in the doc.**
2. **Open, with a stable ID** (`OQ-N`) — a decision the user still owes you, and a legitimate reason for the implementer to stop.
3. **Delegated in as many words** — "any stable sort", "the implementer's choice of container", "error text is theirs to word".

Delegating is a complete specification. Silence is not. Those three are the only legal states, and the difference between an open decision and a hole is entirely whether the doc noticed.

## Where the doc lands

`docs/design/<topic>.md` by default; follow the local convention where the repo splits `docs/plans/` (in-flight RFCs) from `docs/design/`. Either way this is the *planning* tree — the built system's evergreen reference lands in `docs/reference/` (see `system-doc`). Filename is a content noun (`boundary-broker.md`, `adaptive-leveling.md`) — never a date, never prefixed with the tool that wrote it, and never `roadmap.md` in any case: Vantage 0.8.0 reads every file of that name as a roadmap. Use a subject name such as `roadmap-discovery.md` for a design about roadmaps.

## The companion seed — where the material you don't want goes

Altitude says implementation material belongs in an **`implementation-plan`**. The trap is timing: the plan is completed later, so while the design is being argued the material has nowhere to go — and it lands here, in the doc that was supposed to stay at altitude. Fix the timing. **Open the plan as a seed the moment the first piece of it surfaces.**

It lands beside the design, same basename plus `-plan` — `docs/design/<topic>-plan.md` — stamped with `stage: DESIGN` and `status: draft` in frontmatter and `**Status:** 2026-09-05 — seeded during design; not a hand-off, and incomplete until the design is accepted.` The seed sits in the planning tree and takes [a status line](#status--the-word-names-what-is-owed) like everything else there.

**Seed, not plan.** The designer is expensive and is here to think, not to survey the tree. The seed holds what the design work *happened to surface*; it is never filled by going looking. If an entry would need a search to write, the seed gets the search as a note — "check whether `X` still exists before relying on it" — and the planner does it later. Writing the map, the reuse survey, the traps, the tests, or the build order here is the failure this rule prevents: it spends the designer's context on work a mid-tier planner does better and cheaper, once the rulings are in.

**Design-only is a legal instruction.** "Don't write the implementation doc, just the design doc" means exactly that: write this doc, park whatever surfaced in the seed, and stop. Nothing on the plan is owed until the design is accepted.

**What to push into it.** Anything that surfaced during design, is worth keeping, and the user does not need to rule on: dependency and library notes, a schema or signature sketch, migration mechanics, packaging and rollout detail, sequencing below the design's altitude, and the "check whether `X` still exists" notes above.

**What it is not.** It is **not a hand-off artifact**, and an agent must not build from it while it is a seed (`stage: DESIGN`, `status: draft`). A real plan's product is codebase knowledge — the map, the reuse, the traps — and only an agent that has just read the tree can write it. The seed is a parking lot that keeps this doc clean; **`implementation-plan`** owns the gate that turns it into a plan (*The seed stage*) and the planner who works it.

> [!IMPORTANT]
> **No design decision is ever made in the seed.** If writing an entry means choosing behavior — something a reasonable implementer could do differently and get a system that behaves differently — it is not a seed entry. It is an `OQ-N` here. The seed holds settled-but-boring material; it is never where a decision hides.

**Open questions are the growth mechanic.** A seed entry resting on an unruled
question carries a prose link and declares the wait in `depends-on` frontmatter:

```yaml
depends-on: [rate-limiting.md#OQ-4]
```

That question-specific dependency puts the seed under *Blocked* while the question
is open. After compaction, the retained ledger id keeps the dependency valid and
stops the wait; repoint the prose link to `#decision-ledger` because its old anchor
is gone. See **`roadmap`** for dependency semantics.

```markdown
Blocked on [OQ-4](rate-limiting.md#OQ-4) — the retry policy shapes this.
```

Answering a question is therefore two edits, not one: fold the ruling into the body here, then revisit every seed entry that named it. An entry written under a guess the ruling contradicts is precisely what the marking exists to catch.

**Cross-reference both ways.** This doc's **Reads with:** names the seed *and* says it is one. The seed links back here and carries the precedence rule: the design wins on behavior.

## The header block

Everything before the closing `---` **orients the reader and nothing else.** It is a map to the doc, not a compressed copy of it. The design lives in the body; the header says what claim the body defends, why that matters, and where to start reading.

That is the job **In short** keeps failing, and the reason is in the old instruction: told only to fit the design into 2–4 sentences, an author writes until the design is in there, and the result is a paragraph nobody reads. **In short is a thesis, not a summary.** One or two sentences, stating a claim the reader can agree or disagree with.

**Architecture leads; the build does not appear here at all.** An inventory of the change — *"29 keys → 14, no compatibility aliases, family-prefixed names"* — is `implementation-plan` material even in summary form, and it is the most reliable way to turn this block into a wall. What the reader meets first is the idea, not the output list.

**The slots, in this order.** One sentence each; two only if the second earns it. Title, status, **In short** and the ruling line are always present. The rest appear only when they have something to say — drop an empty slot, never pad one.

| Slot | What it says |
| :--- | :--- |
| **Title** | A claim or a question, never a bare noun — "Where review state lives — and why it keeps biting us" beats "Review State" |
| **Status** | Date and evidence supporting the frontmatter stage, without repeating it |
| **In short** | The design as a claim, set as a blockquote — the thesis the body spends its length earning |
| **Why it matters** | The concern that makes this worth doing; what the status quo costs |
| **The shape** | The named components and how they relate — the architecture in one line |
| **Cost** | What this breaks, deletes, or forecloses |
| **Start at** | The one section carrying the load, as a link; everything else falls out of it |
| **Needs your ruling** | Live `OQ-N` links, or **None**. A hand-kept copy of what Vantage's badge and `vantage-check index` compute from the question directives (`question`, or the deprecated `oq`); nothing in Vantage reads it, so it stays true only where `status-lines.sh` checks it |
| **Reads with** | Sibling docs and the companion seed, one parenthetical each saying why |

**Ceiling: one screen, call it 20 lines.** Past that the fix is cutting, never reflowing — anything that will not fit a slot is body material or seed material, and both have somewhere to be.

**Status** is [its own section below](#status--the-word-names-what-is-owed) — it is the line most read and most often false, so it gets the space. Re-stamp it on amendment rather than silently editing it. A **Scope note** naming what was split into a sibling doc joins the header when there was a split.

```markdown
---
status: in-review
stage: DESIGN
next: "Rule OQ-2 — the runtime boundary waits on it"
---

# Twenty-nine keys, and the three that lie

**Status:** 2026-09-05. Nothing built. Evidence verified at `62db92c`.

> **In short.** `config.toml`'s `engine` key welds together two independent
> axes — which model, and where its runtime runs. Splitting them is the whole
> design; six other keys turn out to be aliases for one axis or the other.

**Why it matters.** Three keys are wrong rather than merely confusing:
`gpu_layers` passes a flag `whisper-cli` rejects, so any non-zero value breaks
every transcription.

**The shape.** Two independent tables, `[model]` and `[runtime]`, where one
`engine` enum stands today.

**Cost.** Every existing config file breaks. Nothing has shipped, so no
migration path is written.

**Start at [§3](#3-two-axes-welded-into-one-enum)** — the split. The rest falls out of it.

**Needs your ruling:** [OQ-2](#OQ-2), [OQ-5](#OQ-5).

**Reads with:** [`configuration-surface-plan.md`](configuration-surface-plan.md)
(the implementation plan's seed — incomplete while [OQ-2](#OQ-2) is open),
[`model-benchmarks.md`](../reports/model-benchmarks.md) (every number quoted here).

---
```

## Status — the word names what is OWED

The stage answers ***what does this doc owe someone?*** Use the words below unless the
repository has an established vocabulary. Store the word once in top-level `stage`
frontmatter; the prose `**Status:**` line carries its date, reasons, commit, and evidence,
not the word again. This keeps the document readable in plain Markdown while giving tools
one authoritative value. Vantage reads the stage only from `stage:`, so a legacy prose-only header is invisible to its planning index: no stage in the badge, and never listed under *Ready to build*, *Ready to graduate* or *Stage conflict*. Move the word into `stage:` whenever you touch the doc.

| Word | What is owed | Stamp |
| :--- | :--- | :--- |
| `DESIGN` | A **ruling** from the user (use `status: draft` while rough or seeded) | ISO date |
| `DECIDED` | **Work.** Every ruling is in; nothing is built. On a design doc the first work owed is the plan, completed by the planner; on the plan, the build | ISO date |
| `BUILT` | Nothing. It is a [graduation candidate](#graduation-is-the-cue-and-there-is-no-second-one) | ISO date, commit, and a [measurement clause](#a-built-claim-carries-a-measurement-clause) |
| `GRADUATED` / `SUPERSEDED` | Terminal — this is no longer the live copy, and the line links to what is | ISO date |
| `CURRENT` | To be kept true | **No date** — see below |

**`BUILT`, not `IMPLEMENTED`.** In a census of 87 planning docs, `BUILT` and `SHIPPED` had each been independently coined as exact synonyms across six docs, by agents who had the defined word in front of them and reached past it. When a vocabulary is bypassed that consistently the vocabulary is wrong, not the authors. `BUILT` is what people write unprompted.

**`CURRENT` is the word for a doc that is not a proposal,** and the missing one costs more than it looks: 21 of those 87 docs had no status line at all, and most were evergreen — an index, a roadmap, a runbook, a living record. Nothing on the proposal ladder fits them, so their authors wrote nothing. It is also why `STORIES`, `INVENTORY` and `HANDOFF` turned up in the lifecycle slot.

**With the mapping below, `CURRENT` is `done`: it hides all questions without warning.** Rule or move live questions into an open-stage planning source before using it; leave a roadmap's own stage unset. See **`roadmap`**, *Vantage integration*.

**`CURRENT` takes no date.** An evergreen doc has no moment to stamp, and a date on a living record is a claim nobody re-checks — worse than none, because it reads as a verification that never happened.

> [!NOTE]
> A **`system-doc`**'s `Verified 2026-08-30 against a1b2c3d` is not a counterexample. That is a **verification stamp** — a claim about work someone actually did, bounded by the commit, and the most valuable line in a reference doc. Do not strip it. The rule here is about a *lifecycle* date on an evergreen planning doc, which claims nothing and expires anyway.

**No percentages.** `MOSTLY BUILT` and `LARGELY IMPLEMENTED` both existed in that corpus; both are `DECIDED`. How much shipped is prose, and prose is better at it — *"nine of ten rulings built; the macOS backend is the tenth"* tells a reader more than either word.

**Genre is not a status.** `STORIES`, `INVENTORY`, `HANDOFF` and `DESIGN + CATALOG` all appeared in the slot. What *kind* of document this is belongs in `tags:` or in the title. The `stage` slot holds one word from the repository vocabulary; genre belongs in tags or the title. Keep a prose status line for the evidence and explanation, without repeating the stage.

### A built claim carries a measurement clause

"Built" and "built, and someone watched it run" are different facts, and in that corpus the synonym pair was quietly being used to smuggle the difference: three docs claimed built with **zero runtime observation recorded**, two of them describing a macOS backend no CI job has ever exercised — reading, on the page, identically to a design whose central claim had been measured against a control.

So any `stage: BUILT` claim has supporting prose saying which it is:

```markdown
---
stage: BUILT
---

**Status:** 2026-09-12 (`a1b2c3d`). MEASURED: 40-question list, 171 ms → 0.3 ms
with the rule off, on the corpus in `docs/design/`.

**Status:** 2026-09-12 (`a1b2c3d`). UNMEASURED: the macOS backend ships and no
CI job has ever exercised it.
```

`UNMEASURED` is a legal, respectable state — the point is that it is *said*, not that it is avoided. The two words are deliberately shaped so one regex reads them apart: `\bMEASURED\b` does not match inside `UNMEASURED`, because `N` and `M` are both word characters and there is no boundary between them.

### Frontmatter is a second axis, not a second spelling

| Field | Question it answers | Vocabulary |
| :--- | :--- | :--- |
| `stage` frontmatter | What does this doc owe someone? | The table above, or the repository's vocabulary |
| `status` frontmatter | Is the argument closed? | `draft`, `in-review`, `accepted`, `deprecated` in Vantage |
| `**Status:**` prose | What evidence and date support that stage? | Dates, reasons, commits, measurement clause |

`stage: BUILT` with `status: in-review` is consistent only while no question is open: the
code is in the tree and the argument is still under review. Nothing in Vantage compares
`status` with `stage`. A ruling still owed is an open `OQ-N`, and then `BUILT` is a
disagreement: `planning/stage-disagrees` (a warning) fires when a `ready`- or `built`-role
stage sits over a 💬 (or unmarked) question, and the index lists the doc under *Stage conflict*.
A 🔒 or ✅ question does not trigger it, and a `BUILT` doc with no questions is listed under
*Ready to graduate* whatever its `status` says. Keep an open-role stage and say in the prose status
line what is built, or get the ruling. A lifecycle word never goes in `status` just to make
it visible.

Set `next` to one concrete next step and `depends-on` to actual doc-relative dependencies,
optionally with a live question anchor. Keep detailed gates and evidence in the body.
For Vantage repositories using this vocabulary, declare all six words in `.vantage.toml`,
mapping each to `open`, `ready`, `built`, or `done` (no longer a live proposal); declaring
fewer fails every `DESIGN` plan or `CURRENT` reference on `planning/stage-vocabulary`:

```toml
[planning.stages]
DESIGN = "open"
DECIDED = "ready"
BUILT = "built"
GRADUATED = "done"
SUPERSEDED = "done"
CURRENT = "done"
```

Without the table, `stage` goes unchecked (any word passes) and the planning index has no
*Ready to build*, *Ready to graduate* or *Stage conflict*. Add the mapping under its own
`[planning.stages]` header and leave the rest alone: a key after a table joins it. A role
outside the four invalidates the whole file, so fix one you wrote: `vantage-check` exits 2
on every run, and the server ignores the file, `theme` and `[starred]` included. An unknown
key only warns and does nothing, so fix one you introduced. Never write or change top-level
`target`; only humans edit it. See **`vantage-docs`**, *Getting the binary*, before changing
config for any other exit 2.
Do not hide unanswered questions by assigning their document the `done` role. See
**`roadmap`** for priority ownership and **`vantage-docs`** for tooling.

### Graduation is the cue, and there is no second one

`BUILT` with no question left in question form (no 💬, no 🔒, every ✅ compacted) means hand off to **`system-doc`** — now, not at some later review. ~40 docs in that corpus qualified and sat, waiting for a cue that does not exist, until a whole restructure was needed to route them.

An evergreen reference has no intermediate proposal state. The former spelling
`status: current` is not valid Vantage status metadata: use `stage: CURRENT`,
with `status:` restricted to `draft`, `in-review`, `accepted`, or `deprecated`.

[The default audit](#default-behavior-when-run-by-itself-or-on-an-existing-doc) names
candidates. With declared stages, the planning index's *Ready to graduate* section is authoritative; see **`roadmap`**, *Vantage integration*. Elsewhere (no Vantage, or no declared stages) the shell script's `GRADUATE` notice is the fallback.

### Land the check in the repository

**A rule that lives only in a skill is a rule no repo can check.** This file is user-level, outside every repository it governs; for months nothing in that tree could enforce the vocabulary, and nothing did — 79 of 87 docs were off-vocabulary before anyone counted.

Land the rule in a re-runnable repository gate. With Vantage, declare the complete stage mapping above and run `vantage-check` over the planning tree in that gate: its `planning/*` rules (0.8.0 and later) check every `stage` against the mapping.

Copy [`references/status-lines.sh`](references/status-lines.sh) only for the prose
conventions Vantage does not read: measurement clauses, lifecycle dates, duplicated
stage words, and **Needs your ruling**. Keep its `VOCAB` aligned with the repository
mapping. It is a simple-scalar convention check, not a YAML parser or code audit;
it counts emoji, not directives, so the planning index wins when they disagree.
Without Vantage it is the fallback gate, including legacy prose-only headers during
migration. Adapt word-specific checks if the repository uses other words. Keep
reference trees out of its paths: their verification dates are not lifecycle dates.

```console
$ sh references/status-lines.sh docs/design docs/plans
GRADUATE  docs/design/boundary-broker.md  (BUILT, no questions left — hand off to system-doc)
NODATE    docs/design/glossary-plan.md  (CURRENT takes no date)
UNSTAMPED docs/design/mac-backend.md  (BUILT with no MEASURED:/UNMEASURED: clause)
RULING    docs/design/rate-limiting.md  (Needs your ruling says None, 2 live: OQ-4, OQ-7)
ok        docs/design/two-axes.md
BADWORD   docs/plans/agent-queue.md  (status "SHIPPED" is not in the vocabulary)
```

## Density — no walls of text

The header rule generalizes: **nothing in a design doc is a wall of text.** These docs are scanned before they are read — by the user hunting the decision, by an agent hunting the constraint — and a block of prose is where both go to fail.

The test is not length, it is *kind*. Prose is for **argument**: a claim being earned, a trade-off being weighed, reasoning that only works connected. Everything else is enumeration wearing prose as a disguise.

- **Enumerating → a list.** Three components, four failure modes, six keys. If you can count it, it is a list.
- **Comparing → a table.** Alternatives, risk against mitigation, before against after, who-writes-what.
- **A sequence → numbered steps**, or a Mermaid diagram where the shape matters more than the order.
- **A paragraph past ~6 lines** is a prompt to check which of those it actually was. Some survive the check. Most are a list that got typed as sentences.

Bold the load-bearing phrase in a long bullet so the scan lands on it, and split any section running past a screen into subsections whose headings say something — a heading is the cheapest navigation there is. The **`vantage-docs`** style guide treats an over-long section as a defect in its own right.

## Body — two shapes

Pick the shape that fits; don't force either. Number the sections (`## 1.`, `## 2.`) in long docs; short docs (<250 lines) go unnumbered. In prose, a section number is always a link to the heading it names — a bare one is an error (`ref/unlinked-section`), and it is the reference that quietly survives the renumbering that invalidated it:

```markdown
The sanitiser ordering in [§4.1](#41-the-anchor) is the one place this can be built wrong.
```

**Diagnosis → proposal** (redesigning or extending something that exists):

> verdict/principles up front → what exists today, stated precisely → the gap or diagnosis → the proposed shape → costs and what it deletes → risks → sequencing → **Open Questions** / **Decision Ledger** → prior art / appendices

**RFC** (adding a new capability):

> Goal → Non-Goals → Problem statement → Current state → Proposed solution → Alternatives considered → Impact on existing behavior → Risks → **Open Questions** / **Decision Ledger** → Success criteria

Signature moves, whichever shape:

- **Verdict up front.** Don't build suspense; state the recommendation in the first section and spend the rest earning it.
- **A negative-space section is near-obligatory**: `Non-Goals`, `What this does not license`, `What this proposal does NOT propose`. Scope creep dies here.
- **Alternatives end in explicit verdicts.** Each considered alternative gets a one-line disposition: "Rejected as overkill." "Rejected for v1; can migrate later if the pre-pass proves brittle."
- **Risks as a table** (`| Risk | Mitigation |`) or R-numbered bold bullets with consequences.
- **Costs, honestly.** What the design deletes, what it complicates, what it forecloses.
- **Sequencing as prose** ("What I would build, in order"), not tickets — task granularity lives elsewhere.
- **Load-bearing principles get numbered** (`P1.`, `P2.`) so later sections and sibling docs can cite them.

## The Lifecycle — two phases here, one hand-off out

Design documents evolve through two phases, and then leave this skill twice:

```
┌─────────────────────────────────────────────────────────┐
│ Phase 1: Deliberating (designer)                        │
│ • Full OQ scaffolding (leanings, stakes, context)       │
│ • DESIGN  —  frontmatter: draft / in-review             │
│ • User rules on open questions in-doc                   │
│ • Plan seed: only what the design work surfaced         │
└────────────────────────────┬────────────────────────────┘
                             │
                             ▼ Compaction Trigger
┌─────────────────────────────────────────────────────────┐
│ Phase 2: Settled (designer)                             │
│ • Ruling woven into normative body text (§X)            │
│ • Refuted objections & traps preserved as warnings      │
│ • OQ scaffolding compacted into Decision Ledger table   │
│ • DECIDED — owes work  —  frontmatter: accepted         │
└────────────────────────────┬────────────────────────────┘
                             │
                             ▼ Design accepted, no question open
┌─────────────────────────────────────────────────────────┐
│ Hand-off: the seed becomes a plan (planner)             │
│ • The plan is still a seed (`draft`); nothing builds    │
│ • Planner reads the tree at a stamped commit            │
│ • Map, reuse, traps, tasks, gates → plan: DECIDED       │
│ • This is the stage between accepted and built          │
└────────────────────────────┬────────────────────────────┘
                             │
                             ▼ Implementation lands (implementer)
┌─────────────────────────────────────────────────────────┐
│ Phase 3: BUILT → hand off to `system-doc`               │
│   (or `doc-constellation` when ≥ 3 coupled mechanisms)  │
│ • Reconciled against the code as actually built         │
│ • Alternatives, risks, sequencing, ledger stripped      │
│ • Rewritten at docs/reference/; THIS doc is deleted     │
└─────────────────────────────────────────────────────────┘
```

Phases 1 and 2 are this skill. The hand-off is **`implementation-plan`**'s: it owns
the gate, and the planner who works it. Phase 3 is **`system-doc`** (for a single-file
reference) or **`doc-constellation`** (for a 4–8 file subsystem reference) — a different
reader (a maintainer, not a decider) and a different genre, so it lives in its own
skill. If the codebase has already diverged from earlier rulings or was built without a
design doc, enter through **`architecture-realignment`** first (which freezes code edits,
runs three-way archaeology across sessions, docs, and code, and uses this skill in Step 3
to converge the target architecture before planning deletions and implementation).
Everything below covers phases 1 and 2.

---

## Review iteration — narrative forward logic, the Vantage thread protocol, and the first-time state

During design deliberation — whether starting from a greenfield `design-doc` or converging a target architecture in Step 3 of **`architecture-realignment`** — the user comments on sections, pushes back on mechanisms, identifies edge cases, and clarifies requirements. The document must absorb these revisions without degrading into an archaeological transcript or a circular logic puzzle.

### The First-Time State Principle

*(Zero Process Scarring)*

> [!IMPORTANT]
> **Update the document to the state it would have been in if the author knew this context the first time.**

When a review comment changes an assumption, constraint, or component design:
- Ask: *"If I had known this from day one, how would this document read?"*
- Rewrite the document from that premise.
- Present the resulting architecture cleanly and directly, as if conceived with full knowledge from the beginning.
- A reader picking up the document should never see the seams of the review. The document is an architectural specification, not a log of the conversation that produced it. All historical ruling provenance lives solely in the bottom **Decision Ledger** (`D1`, `D2`, …), never in explanatory body paragraphs.

### The Vantage Thread Protocol (Two-Channel Split)

When the user leaves review comments on a document (via Vantage threads, PR review comments, or inline notes), every comment triggers a strict two-part response that separates **conversational explanation** from **document state**:

```mermaid
sequenceDiagram
    participant Owner as Owner (Vantage Thread)
    participant Designer as Agent (design-doc)
    participant Doc as Document on Disk

    Owner->>Designer: "Why didn't we use a message queue here?"
    Designer->>Doc: 1. Rewrite section on disk so the invariant/constraint is self-evident to a fresh reader (zero defensive scar tissue)
    Designer->>Owner: 2. Reply directly in Vantage thread explaining the trade-off + naming what changed in the doc
    Note over Owner,Designer: If debate continues, it stays in the Vantage thread — never in the document body.
```

1. **Answer the human in the thread; fix the blind spot in the document:**
   When the user asks *"Why didn't we use a message queue here?"*:
   - Put the direct conversational answer in the **Vantage reply thread**.
   - Ask yourself: *"What was missing or unclear in the prose that caused a smart reader to ask this?"* Then **rewrite the document section** so that a fresh reader reading the page for the first time sees the governing constraint immediately and *never has the question in the first place*.
2. **Never copy the thread debate into the document:**
   If the user's question is a clarification or devil's-advocate probe and the architecture does not change, sharpen the clarity of the governing section without adding a defensive paragraph about message queues. If the choice is still contested, keep the debate **in the Vantage thread** (or file an `OQ-N`) until the user rules.
3. **Save the document to disk before posting the reply:**
   Review tools read the file on disk when the reply is delivered. Always write and verify the updated file first, then post the reply naming the exact section rewritten and what changed.
4. **Prefer one restated section to five scattered patches:**
   When multiple comments cluster around one mechanism, delete the scarred paragraphs and write one unified, forward-reading section that satisfies all of them at once.

### Narrative-driven forward logic (No "Logic Puzzles")

A design doc is an argument and a system model that moves strictly forward:

```text
Problem statement → Constraints & Principles → Vocabulary & Data Shapes → Proposed Architecture (Intake → Output) → Invariants & Guarantees
```

Human working memory is finite. A document that forces the reader to jump to Section 6 to understand a term used in Section 2, and then to Section 9 to understand a state flag in Section 6, is a **logic puzzle**, not an architecture document. Enforce both **argument forward flow** and **topological concept ordering**:

- **Trace the forward logic from its root premise.** Adjust the problem framing or guiding principles upstream so the new design choice is the natural, logical outcome of the updated premise.
- **Do not patch the conclusion while leaving the old premise intact.** A document that states premise A in the principles section, proposes design B in the architecture section, and then tacks on "but we actually do C because of premise D" has broken its forward logic. Rewrite the principles with premise D, so the architecture section introduces design C directly.
- **Vocabulary and data shapes before mechanisms:** Define every domain term and core state ownership *before* the first paragraph that uses them as inputs. State what each coined term is, mark it `*(coined here)*`, state what it is **not** (its boundary exclusion), and never define a concept solely by naming a code struct or function symbol.
- **Producer before consumer (causal order):** Follow the actual lifecycle or signal path from intake to output. Never explain how a downstream consumer reacts to a state flag before explaining what upstream mechanism produces that flag and why.
- **Zero forward-dependency loops:** A high-level overview may list child sections in a roadmap table, but no explanatory paragraph in Section $N$ may require the reader to have already read Section $M$ ($M > N$) to understand the sentence in front of them.

### Banned: Conversational accretion and review rot

Conversational accretion rots a document into an unreadable, fragmented context dump. The following patterns are strictly forbidden:

1. **No conversational markers or attribution:**
   - ❌ *"Per reviewer comment...", "In review, the user pointed out that...", "As discussed in chat...", "In response to feedback...", "We discussed whether..."*
   - ✅ State the fact about the system: *"The queue drops unauthenticated messages immediately."* The document speaks with a unified authorial voice about the system, never about the meeting.
2. **No track-changes prose or changelog sediment:**
   - ❌ *"Originally the transport section proposed a centralized daemon, but this was revised to a client library because...", "Update (turn 4): we decided to...", "Addendum to Persistence:", "Revision notes:", "Clarification:"*
   - ✅ Replace the section with the client library design. Delete the obsolete daemon proposal.
3. **No dead branches left dangling with inline repudiation:**
   - When an approach is discarded during review, remove it. Do not leave dead architectures in the body surrounded by paragraphs explaining why they were abandoned.
   - *The Trap Exception:* If the discarded alternative is an intuitive trap that a future engineer would naturally re-derive, capture it as a forward-facing principle, constraint, or `> [!WARNING]` about the *system* (e.g. `> [!WARNING] Do not retry on 429 without backoff because the upstream rate limiter resets per window`). See [the trap test](#critical-rules-for-compacting). Never write it as review minutes.
4. **No half-document, half-conversation hybrids:**
   - Never intersperse dialog, user quotes, agent explanations, or discussion notes into the document body.
   - The discussion lives in the Vantage thread or conversation. The durable document holds only the settled, forward-logic result.

### The review iteration workflow & four-pass editorial scrub

When review comments arrive:

1. **Classify each comment:**
   - *Direct design change or constraint:* Identify which sections' forward logic is affected.
   - *Reviewer question or clarification probe:* Answer directly in the Vantage thread, and identify what blind spot in the prose caused the question.
   - *Settled ruling on an Open Question:* Follow the [Answering Protocol](#answering-protocol) — fold the ruling into the body, compact to the Decision Ledger.
   - *Subtle trap or refuted intuition:* Formulate as a forward-facing warning or invariant.
   - *Genuine unresolved architectural fork:* File as a new `OQ-N` with setup walkthrough and options.
2. **Refactor upstream premises and rewrite affected sections in place:** Update problem framing, constraints, or principles so the revised architecture follows naturally. Completely replace obsolete text on disk *before* posting thread replies.
3. **Run the Four-Pass Editorial Scrub before handing the document back:**
   - **Pass 1 — Topological dependency check:** Read from line 1 to the end, tracking every domain term, state variable, and mechanism. Whenever a paragraph uses a concept that has not yet been introduced, move the definition earlier or reorder the sections so inputs precede outputs.
   - **Pass 2 — First-Time Test & scar-tissue excision:** Search the body for review sediment (*"Note:"*, *"Clarification:"*, *"Unlike"*, *"Previously"*, *"Because we rejected"*, *"In round"*). Ask: *Could someone reading this for the first time tell that a debate or misunderstanding took place?* Rewrite every hit into timeless normative prose, moving any ruling provenance to the bottom Decision Ledger (`D1`, `D2`, …).
   - **Pass 3 — Altitude and density trim:** Cut throat-clearing introductions, restatements of the same invariant across multiple sections, inline `(a), (b), (c)` running lists inside paragraphs, and per-file edit minutiae that belong in the `implementation-plan` seed.
   - **Pass 4 — Mechanical verification:** Run `uvx vantage-check <path>` and fix every broken anchor, unlinked section/question/filename reference, or directive error before reporting completion.

---

## Phase 1: Open Questions (Deliberation)

During active design deliberation, end the document with an **Open Questions** section. These are **unresolved design decisions that need the user's ruling** — not TODOs, not bugs, not things you could decide yourself.

**A question that is not filed does not exist.** A design decision needing the user's ruling counts as a question only when both hold: it is written in its owning document as a numbered question with its directive (below), and — where the project keeps a roadmap — a bare link to that document or a link to the question's own anchor on at least one roadmap routes it (see **`roadmap`**, *Vantage integration*). Anything short of that is not a question: not a question raised in chat, in an agent's notes or a commit message, not one phrased as prose in a body section, and not one sitting in a document no roadmap reaches. Do not count it, list it, or ask the user to rule on it. In particular, never report the filed questions and then append unfiled ones — "four questions in the doc, and also these two" is the failure this rule exists to prevent. The unfiled two are not a supplement to the list; they are not questions at all.

When a candidate question occurs to you while working, there are exactly two moves. **File it:** write the full scaffold into the owning document and, in the same update, check its routing — add the bare document link or question-anchor link to the roadmap at its intended place if no link reaches it yet. **Or dispose of it without filing:** decide or investigate it yourself if it is yours to settle, record it as a body fact or a `next:` step if it needs work rather than a ruling, or drop it if the work is not committed to it. Mentioning a candidate to the user so they can file it is not a third move. A question you discover already filed but unrouted is a filing defect, not a second, informal queue: route it or remove it in the same pass, before reporting, rather than presenting it under *Not on a roadmap* as though the user could answer it there.

Scope: this governs design decisions awaiting a ruling. An ordinary conversational clarification, an operational ask, or a small question unrelated to a design choice is not an Open Question and needs no filing. That is not a loophole: if the answer would settle a design choice the user must rule on, it is a design question, and it gets filed or it does not get asked. Where the project keeps no roadmap, do not create one for this rule — the document alone is the filing.

**A question that is parked is work that is parked.** Filing a question does not license proceeding
on a guessed answer, and an operator's silence is not an answer: the work that depends on the ruling
stops, and the document says what stopped. Work that does not depend on it continues — see
**`engineering-principles`**, `scoped-autonomy` and `three-step-operator-loop`.

**Before opening a question, search the corpus for a ruling on it.** Decision Ledgers are per-document, which is exactly what makes a collision between two of them invisible: a subject settled last month in a sibling doc's ledger arrives here looking brand new, the design re-litigates it, and the second ruling can land flatly contradicting the first with nothing in either document admitting the other exists. So grep the docs tree for the subject before you write `OQ-N`. If a prior ruling turns up, the question is no longer the original question — it is **"does that ruling still hold?"**, asked with a link to the ledger row, the date it was made, and what has changed since. A ruling that holds costs one line and no user turn; one that doesn't gets overturned deliberately, in both documents, instead of by accident in one.

Use status emojis at the start of each question title. The emoji is the question's state; **`vantage-docs`**, *Open Questions & Decision Ledgers*, owns the directive and its syntax:
- 💬 **Open Question:** Active decision awaiting user ruling.
- 💬 🤷 **Preference Question:** Awaiting a ruling on taste, with no technical grounds to lean. It is open, not deferred; use 🔒 for a genuine wait.
- ✅ **Answered / Resolved:** Decided question (awaiting compaction).
- 🔒 **Blocked:** Blocked on an upstream decision, an experiment or other external input before it can be answered.

### Write the question as a walkthrough

A question is answered from its own card, usually without the rest of the document open. So it has to carry its own story: the situation that forces a choice, in words a reader new to the document can picture. A question that is accurate but has to be decoded first is the failure this section exists to prevent — the title in the document's own framing, options that are labels whose consequences live elsewhere, and the reason it is a question three sections away. This one is quoted as a specimen, not a template:

```text
💬 OQ-7: Is the queue's own recheck report enough, dropping D-5's eligibility half?
   The build declared no eligibility check (D-5 says why). The report is the
   daemon's stderr line at each recheck and its --check; no launch prints one (§14).
   - A — Keep D-5. B — An eligibility check with alternatives…
```

Every question opens with four beats, in three or four sentences:

1. **Who, and what they have.** A named person in a concrete situation: "Priya's PR is in review when a reviewer sends it back for a fix."
2. **What they run.** The exact command, push, or click.
3. **What happens today.** The visible result, with the real message where there is one.
4. **Why that leaves a choice.** The one decision the situation forces.

Then:

- **The title is the question a user would ask**, not the document's framing of it. "Should a reviewer be warned when a PR changes under them?" — not "Is the queue's own recheck report enough, dropping D-5's eligibility half?"
- **Each option says what the person would see.** Not "Keep D-5", but "the recheck says nothing; the daemon's log and `--check` are where you find out." Give each option's cost in the same terms: the line they read, the refusal they hit, the step they take.
- **Give the size of the problem when the answer turns on it.** When an option proposes a mechanism — a table, a new extension point, a config key — say how many real cases it serves today, which are known, and how much is unsurveyed. Mark guesses as guesses. Three rows do not need an extensible table, and the reader cannot see that from the proposal.
- **Say why it is like this, from the decision that made it so.** When the question rests on an earlier ruling, state that ruling in plain words, with its date and the user's own reason quoted. When a constraint comes from a mechanism rather than a principle, say so — otherwise the question reads as an exception to a rule nobody made.
- **Separate what blocks from what seems to block.** A question that looks like "must this be a plugin?" is often really blocked by a separate rule, "plugins may be named only in user config". Name the real blocker; the apparent one sends the reader to the wrong decision.
- **No coined term the choice does not turn on, and none at all in the options.** A term that stays is defined in a phrase where it appears. Options never use the document's internal ids, section numbers, or decision codes.
- **Recommend, and give the one reason that carries it.** A leaning the document cannot defend in a sentence is flagged as weak rather than presented as settled. When the user pushes back on a leaning, re-examine that reason instead of restating the leaning with more qualifications.

Per-question format:

```markdown
## Open Questions

1. 💬 **OQ-1: Should a PR that was sent back for a fix rejoin the review queue at the back?**

   Priya's PR is in review when a reviewer sends it back for a fix; she pushes the
   fix an hour later, and two other PRs merged while hers was out. Today her PR
   rejoins the queue at its old position, so the next reviewer reads a diff that no
   longer matches `main`. Re-checking costs a reviewer a turn, and dropping to the
   back costs Priya a day.

   - **A — Back of the queue.** Priya waits behind everything opened since. The
     reviewer always reads the fix against the `main` it will merge into.
   - **B — Keep its position.** Priya's fix is reviewed within the hour, but the
     reviewer may be reading it against a `main` that moved.

   <!-- vantage: question id=OQ-1 leaning="A (Back of the queue) — the fix might interact with what merged while it was out." -->

   _Leaning:_ A (Back of the queue) — the fix might interact with what merged while it was out.

   **Answer:**
   > _(empty — fill in when decided)_

2. 💬 🤷 **OQ-2: Should the default theme be dark or match the system?**

   <!-- vantage: question id=OQ-2 leaning="Match system — pure preference, and the OS already knows." -->

   _Leaning:_ Match system — pure preference, and the OS already knows.

   **Answer:**
   > _(empty — fill in when decided)_

3. 🔒 **OQ-3: How large is the retry budget?**

   <!-- vantage: question id=OQ-3 -->

   Waits on the load test, which determines how long a fixed PR may wait.

   **Answer:**
   > _(empty — fill in when decided)_
```

Format rules:

- **One question per numbered list item, each part a paragraph of its own** — the title line, the setup story, the options list, `_Leaning:_`, `**Answer:**` — with a blank line before each. A `_Leaning:_` run into another paragraph is not laid out as the leaning (`vantage/question-layout`). Outside a list, a question runs on to the next heading, rule or question, so prose after it reads as part of it.
- **Emoji prefix + stable ID + the question as the bold title**: say in one line what is being decided, readable on its own; it is the planning-page card's headline.
- **Below the title: the setup story, then the options, and nothing else.** Evidence, deliberation history and cross-references stay in the body and the question links there; a link is not a substitute for the story, and the story is not background. No history in a question: when it moves, rewrite it in place, as a leaning is replaced. Vantage's `planning/question-length` warns past 120 words, not counting the `_Leaning:_` paragraph or anything from `**Answer:**` on — a default measured on id-shaped questions, so a question written this way runs 130–180 in practice. When a document's questions are consistently story-shaped, the limit is the wrong limit: propose `max-words` under `[check.rules]` to the user and say why. **Never cut the story to pass the check.**
- **Options are lettered and belong on separate lines.** Label each option with a capital letter (`**A — ...**`, `**B — ...**`, `**C — ...**`), each in its own indented bullet under the question, with a short description and the material trade-off. Leave a blank line before and after the nested list so it stays inside the question in Markdown. Never use unlettered bullets or run `A: … B: … C: …` together in a paragraph — not in the question, context, or leaning. Keep the story and the options easy to scan before the answer block; don't bury the choice in a long introductory sentence.
- `_Leaning:_` — your current best guess with brief rationale. When the question has lettered options, reference the recommended option by letter (for example, `A (Back of the queue) — ...`) in both `_Leaning:_` and the directive's `leaning=` attribute. Every open question has one; a 🔒 blocked question need not. For an open question, "I genuinely don't know" or deferring to user preference (🤷) is itself a leaning worth stating. **A leaning is replaced, never versioned.** There is no "Leaning (second version)" and no "Leaning (fourth version, and it is review's)" — a leaning is what you think *now*, so when it changes it changes and the old one goes. If *why* it changed is load-bearing, that reason is a fact about the system: state it in the body as one. The leaning is not an autobiography of the design.
- `**Answer:**` on its own line, then a blockquote starting as `_(empty — fill in when decided)_`.
- **A question directive on every question** (Vantage 0.8.0). **`vantage-docs`**, *Open Questions & Decision Ledgers*, owns its name, keys, attachment and checks, including when an open question keeps the deprecated `oq`. Changing the marker changes nothing else about the directive, except that an `oq` becomes `question` in the same edit: `oq` on a 🔒 or ✅ question is an error (`vantage/question-name`). A green check does not prove every question has a directive.
- Stable IDs are mandatory so plans, sibling docs, and code comments can reference them as blockers — the id is also the question's anchor, so it is the letters `OQ`, a hyphen, an optional short uppercase prefix, then digits. Prefix the ids in both documents whenever two docs reference each other's questions; a bare number cannot say which document's fourth question you meant.
- **Cite a question as a link, never as bare prose** — to its own id while it is in flight, to the owning document's Decision Ledger once it is compacted. Same for `§` section numbers and for filenames. See the **`vantage-docs`** skill; `vantage-check`'s `ref/*` rules are errors.

### Answering Protocol
The user answers in place. Either they fill in the blockquote without erasing the question context, or, in Vantage, they comment on the question — **Take this leaning**, **Answer…**, or a comment on any part of it, in review mode or on a planning-page card — which reaches the agent through Copy or the planning page's **Copy answers**. Vantage 0.8.0 shows any such comment as the question's answer, waiting on the agent, until the agent replies; `vantage-check index` reads no comments, so it still lists the question as open. A comment is as much a ruling as a filled blockquote: record it as the Answer, process it as below, and reply through the review inbox. A comment that asks rather than rules gets a reply and no ruling, and the question then needs the user again.

**A follow-up question is answered by revising the question, in place.** When the user asks about a question — "why is this a plugin?", "how many presets are there?", "is that the only case?" — the answer is folded into that question's own setup: the expanded story, the missing size, the paragraph on why it is like this. It is not a new *Answers* section, an appendix, a longer list of cross-references, and above all not a restatement with more qualifications. That last one is the failure to watch for: the reader learns nothing they can picture, and asks again. The test is that someone reading only the question block now has the context that prompted the question, in the same plain story form. Evidence and history that will not fit the story go in the body section the question links to — some documents keep one per question, headed `Background to OQ-N`.

**An open sub-point is its own question.** If something still needs a ruling, it is a full question with its own setup and directive, never a "please confirm X" line tucked into another question or a status paragraph. Open means in the current set; a point that is not open does not belong there at all. Hiding one inside another question reads as settled when it is not.

**Record a clear ruling before any downstream work that depends on it.** Fold it into the governing body text, compact the settled question into the Decision Ledger, repair the inbound links that pointed at its anchor, and save the coherent update **in the checkout Vantage serves** — before launching or continuing implementation, a design writer, an independent review, or a batch of repairs. Do not wait for a whole-document revision, a full test suite, a release, or a commit. An edit saved in another worktree does not update the interface, and a reply in chat is not a recorded ruling.

Then, in the same turn as that saved update:

- Flip `💬` to `✅`, append `— RESOLVED (<date>)` to the title, record the answer, and in the same edit rename an `oq` directive to `question` (see **`vantage-docs`**).
- Fold the ruling into the body section it governs rewritten to [the first-time state](#the-first-time-state-principle), then compact the question into the Decision Ledger ([below](#compaction-fires-on-answering-not-on-a-threshold)). Never leave conversational residue ("per the answer to OQ-X") in the narrative body. The `✅` state lives between these two bullets and nowhere else.
- If the answer rejects your leaning, the leaning goes — it was a guess and it was wrong. What survives is anything the user's reasoning established as a *fact about the system*, and that belongs in the body, in the present tense, framed as a fact rather than as the correction of one.

Update `status`, `stage`, `next`, and dependencies only as far as the ruling warrants. **A decision is not evidence it has been implemented**: do not claim `accepted` while any question is open, or use a built stage to hide unbuilt work. A clarification request closes nothing — reply without recording a ruling, and leave the question open. A partial answer records the part that settled and leaves a narrower open question, with its own directive, for the rest.

**Save each coherent update as it lands**, rather than holding the whole batch for one write; the main agent records rulings before handing the affected documents to a writer. Check the changed and referring documents, then deliver the comment responses promptly — without waiting for downstream work or the rest of the batch. A response may honestly say "recorded the ruling; implementation remains pending"; it may not claim the interface updated on the strength of chat, a brief, or an edit saved in an isolated worktree.

---

## Phase 2: Compaction & Decision Ledgers

Once questions are answered, preserving 300+ lines of discursive OQ scaffolding buries any remaining live questions and degrades the document's utility as a system reference.

**The Golden Rule of Compaction:** *Never lose a decision; always lose the deliberation.* A decision's durable form is a Decision Ledger row plus normative body text — never an ever-growing question scaffold. The leanings, the drafts and the argument that got you there are what compaction is **for**, and git already has them.

### Compaction fires on answering, not on a threshold

**Answering a question is two edits, not one: record the ruling, then compact it — same turn, every time.** An answered question never survives a single commit in question form. **Same turn is a floor, not a deferral:** a long turn that starts downstream work before the saved update has already broken the rule. Publication waits for no batch, review, or commit — only for the document to be coherent ([above](#answering-protocol)).

Thresholds — "compact once answered outnumber open", "once the OQ section passes ~20–25% of the document" — read like rules and behave like nothing at all, because a threshold needs someone to be measuring and nobody is. A doc discovered sitting at 31% scaffolding is the *expected* outcome of a threshold rule, not a lapse in following one. The trigger has to be an event you cannot miss, and there is exactly one: **a ruling arrived.**

Two sweeps survive, and both are recovery rather than routine:

1. **Standalone invocation:** running `/design-doc` with no drafting prompt — compacts whatever the two-edit rule missed, and runs [the audit pass](#the-audit-pass--overturn-dont-annotate).
2. **Last question closed:** when the final `💬` is answered the doc changes genre, from a thing being decided into a description of a system. Compact, verify `status: accepted`, and, where the project keeps a roadmap, review it in the same commit. Its badge updates itself, so edit it only if the entry's position, reason or links must change.

### The Decision Ledger Format
Replace verbose answered OQ blocks with a concise, greppable table:

```markdown
## Decision Ledger

| ID | Ruling / Decision | Date | Settled in | Built |
| :--- | :--- | :--- | :--- | :--- |
| OQ-1 | Server-side watcher; drop client-side state | 2026-08-16 | [§3.2 Review Daemon](#32-review-daemon) | ✅ |
| OQ-2 | Back of queue on re-entry to prevent race | 2026-08-16 | [§4.1 Merge Flow](#41-merge-flow) | ✅ |
| OQ-3 | 5s busy timeout on SQLite WAL writer | 2026-08-17 | [§5.4 Persistence](#54-persistence) | — |
```

**The `Built` column is filled from the tree, never from the commit messages.** It is the cheapest thing in this file and it earns its keep immediately: on a 31-row ledger it was the only reason a ruled-but-unbuilt decision was findable without walking every row by hand. It turns *"is this design partly fiction?"* into a table lookup, and it is what decides the [status line](#status--the-word-names-what-is-owed) — a `—` anywhere in the column means the doc is `DECIDED`, not `BUILT`.

> [!WARNING]
> Filling it from `git log` defeats the whole point. A commit message is the author's claim that they built the thing, which is the same optimism the ledger row already carries; checking it twice from one source is not checking it. Open the tree.

### Critical Rules for Compacting

**Every ruling that proposes a fix states its tier.** A recurring failure is fixed structurally, or
made visible where it happens, or written down as a procedure — in that order, stopping at the first
rung that is achievable. A ledger row whose fix is "remember to" is a tier-3 row, and says so — see
**`engineering-principles`**, `principle-zero`.

1. **IDs are an API — Never renumber or re-spell:**
   An ID may be cited in code comments, PRs, task tickets, or sibling docs. Before compacting, grep the repo for it. The Decision Ledger must retain the exact ID and spelling so all cross-references resolve.

   Compaction also **deletes the question's directive (by then a ✅ question's `question`), and with it the anchor its id provided.** Every inbound link that pointed at `#OQ-N` now points at nothing. Repoint them at the ledger (`…#decision-ledger`) in the same saved update that compacts, and the same commit when there is one.

   **Grep the code, not just the docs** — this is the step that gets skipped, and the breakage it leaves is the kind no linter will ever report:

   ```console
   $ rg -n 'OQ-[A-Z]*[0-9]'          # the whole repo: code comments, tests, tickets
   $ uvx vantage-check docs/          # the doc half: link/dead-section-anchor (checker: vantage-docs, Getting the binary)
   ```

   Run the checker on every referring document; it catches dead anchors only there.
   A question id cited in a source comment is invisible to Markdown tools, so the
   unscoped search is mandatory. Keep the id in the ledger row. Leave a
   `depends-on` question fragment intact: the retained id satisfies the dependency
   and stops waiting after compaction; changing it to the ledger heading would wait
   on the whole document instead. **`roadmap`** owns that dependency behavior.

2. **What compaction is allowed to DESTROY:**
   - Superseded agent leanings and deliberation drafts (git history preserves how you got there).
   - Verbose `**Answer:**` blockquote framing.

3. **What compaction MUST PRESERVE in the body text:**
   - **The ruling & reasoning chain:** Move the ruling into the normative text of the section it governs (§X).
   - **Refuted objections & known traps are DOCUMENTATION, not history.**
     If an objection was investigated and proved false (e.g. "No permanent lockout, verified at runtime.go:550"), or an alternative was rejected due to a subtle invariant ("Do not retry a1003b9 because X"), this is **load-bearing rationale**. Weave it directly into the relevant body section as a forward-facing statement or alert (`> [!WARNING]`).
     *A future reader who re-derives a refuted objection or hits a known trap costs far more than the lines saved.*

   **The test: a trap, or just a correction?** "Refuted objections are documentation" gets over-applied to every wrong claim the doc ever made, and that is one of the two ways a design doc turns into a changelog. Only a correction that would lead a reader to **re-derive a wrong conclusion, or build the wrong thing,** earns a line in the body. A stale line number, a wrong count, a commit SHA that never existed, a symbol that got renamed — these have **zero reader value once fixed.** Fix them silently.

   **Forward-facing, in practice.** "Weave it in as a forward-facing statement" is an instruction nobody can follow without a pattern, so here is the conversion. The reader needs to not-make-the-mistake; they do not need the minutes:

   ```markdown
   <!-- ❌ about the document -->
   §4 claimed the key was a gate. Corrected in review 2026-09-10: it is not,
   because the gate was deleted in OQ-TP9.

   <!-- ✅ about the system, and shorter -->
   The key discloses; it does not gate. (Gate is the intuitive reading and it
   is wrong — that gate was deleted in [OQ-TP9](#decision-ledger).)
   ```

   The rejected version is *about the document*: it needs the reader to hold a
   history in their head to extract one fact. The kept version is about the
   system, names the wrong intuition so it cannot re-form, and is shorter.

4. **Fresh Agent Caution (Distinguish archaeology from load-bearing warnings):**
   - Compacting in the same session as the rulings is best.
   - If you are a fresh agent compacting a doc you didn't write: **read the git log and diffs first**. A refuted objection ("verified against code at file.go:123") looks like historical archaeology in a diff, but it is actually the reason the ruling is safe. Do not over-delete — and note that the trap test above cuts both ways: it is what tells you a refuted objection is load-bearing, and equally what tells you a corrected line number is not.

5. **Frontmatter Status Verification:**
   - `status: accepted` is load-bearing. Before stamping `status: accepted`, verify mechanically that zero unanswered questions remain, including 🔒 blocked ones.
   - **Never copy `planning-actions: none` onto an unbuilt `DECIDED` design doc** unless you are intentionally opting it out of `tillr item sync --roadmap` and Vantage's *Ready to build* list. Copying `planning-actions: none` from a reference or template doc silently suppresses both.

---

## The audit pass — overturn, don't annotate

A third operation, and neither of the other two does any of it: **take every claim the doc makes about the tree and try to break it against evidence already in the tree.** Drafting adds claims and compaction reorganises rulings; nothing rechecks. On a doc that has been open more than a few days this is the highest-yield hour available, and it is worth running deliberately rather than noticing things in passing.

Run it adversarially. You are not proofreading your own doc, you are trying to catch it lying.

- **Negatives are the highest-yield category.** "`X` has no caller." "The class is empty." "Nothing reads this table." "That path is unreachable." A negative is precisely where a reader stops checking — it closes an avenue, so nobody walks down it — and it is the easiest kind of claim to get wrong, because it is only ever proved by an exhaustive search that probably wasn't. Re-run the search, and widen it past the obvious spelling: calls through an interface, reflection, generated bindings, a name assembled in a config string, a test.
- **Dated evidence expires.** Every `file.go:123` and every "verified 2026-08-12" gets re-read at the current commit, not assumed.
- **Then the load-bearing ones.** Claims a ruling was made on top of. If one of those falls, the ruling it justified is back open.

**Overturn; do not annotate.** The description of the design is [rewritten in place](#how-the-doc-evolves), so a broken claim is corrected and the page then reads as though it never said otherwise — no footnote, no strikethrough, no "(note: this turned out to be false)". Nobody needs a monument to a sentence that was never true; they need the page to be right. What survives an overturning is only what passes [the trap test](#critical-rules-for-compacting) — a correction a reader would otherwise re-derive — written forward-facing, as a statement about the system rather than about the doc's past.

**If a ruling falls out, say so out loud.** An overturned claim that a decision rested on does not quietly become a body edit: reopen the question as a live `💬` carrying the evidence that broke it, and put it back in front of the user.

## How the doc evolves

A design doc holds two kinds of content, and they take **opposite** editing rules:

| Content | Rule |
| :--- | :--- |
| **The description of the design** — what the thing is, how it is shaped, what it costs | **Rewritten in place to be currently true.** No stratum, no postscript, no "corrected in review". |
| **The record of decisions** — which rulings were made, when, and where each one landed | **Append-only.** That record is the [Decision Ledger](#the-decision-ledger-format), and it is the only append-only thing in the document. |

**"Nothing is deleted" is a rule about the second row only** — and it has to say so, because unscoped it reads as covering both, and then it wins. It wins on frequency: compaction waits for a ruling to arrive, while "annotate, never edit" applies to every keystroke in between. Every correction becomes a permanent stratum, and the doc turns into a transcript of its own review. The end state is observable and it is not subtle — a 2,000-line document carrying fifty-odd ⚠ markers and 640 lines of Open Questions for three live questions, where finding out what is true *now* means date-sorting the page.

Review comments are rewrite prompts, not addenda. If you catch yourself writing "Per review comments...", "The reviewer noted that...", or preserving discarded proposals as historical strata in the narrative, stop: rewrite the section to [the first-time state](#the-first-time-state-principle). Deliberation belongs in git history; the document body must preserve narrative-driven forward logic.

### When the doc itself is overtaken

These mechanisms are for a change of **status**, not a correction of a claim: the world moved, the body now describes a system that no longer exists, and rewriting in place would mean rewriting all of it. Once the design is built the doc stops accreting these and graduates via `system-doc` instead.

- Add a **dated postscript blockquote at the top** saying what changed and where the current story lives — and preserve the body's original tense, saying so explicitly ("the body below describes the architecture as it was before that work").
- Append **`## Follow-up:`** sections rather than rewriting settled ones.
- **Inside a body you have deliberately frozen that way**, a claim that is now false gets a **`### ⚠ Retracted:`** heading — you gave up the right to edit in place, so marking is all that is left. Outside a frozen body there is no such thing as a retraction; the claim is simply corrected. **⚠ markers accumulating in a doc that is still being actively edited means this rule is being misapplied** — they belong to frozen text, and frozen text is rare.
- When one use case grows its own blockers, **split it into a sibling doc** and announce the split in a Scope note.

## Roadmap sync — this doc is not the index

The source document owns its `status`, `stage`, `next`, dependencies, question scaffolds,
and evidence. The **`roadmap`** skill owns the priority list and its ordering reasons.
Review both in the same commit; do not copy stakes, leanings, stages, or question counts
into the roadmap. If only source state changes, its existing priority link may need no edit.
Do not create a roadmap as a side effect when the project has none.

See **`roadmap`**, *Doc changes and roadmap review belong together*, for the source-change
review table and *Vantage integration* for routing. New committed work needs a
link from at least one existing roadmap; heading-only links do not route rulings,
although their badges look current. After changing questions, stages, or links,
inspect `vantage-check index` for *Not on a roadmap* and *Stage conflict*; neither depends on the roadmap `--roadmap` picks. Do not duplicate question scaffolds.

**Ready is a source claim, not a roadmap decoration.** The implementer builds from the plan
alone; the design serves the planner who writes it and the reviewer. If agent investigation can
close a gap, make that the source's next action; stop only at a genuine owner gate.
See [the gap test](#the-gap-test).

## Style & Formatting

Follow the **`vantage-docs`** style guide for core Markdown formatting (YAML frontmatter, callout alerts, Mermaid diagrams, KaTeX math, tables, line anchors), for its **Defined Terms** rules, and for its **Open Questions & Decision Ledgers** section — which owns directive syntax and checks, the id grammar, and the rule that a reference is a link. This skill owns the question scaffold, emoji legend, answering, and compaction. The Vantage conventions restated here are 0.8.0's unless stated otherwise: `question`, `fallback`, planning frontmatter, stage roles, `planning/*` rules and `index` arrived in 0.8.0; `oq` (deprecated in 0.8.0), the id grammar and `ref/*` are older.

- **Design docs are where terms get coined**, so the defining discipline binds hardest here. Naming a new component, mode, or state *is* coining a term: define it at first use, mark it `*(coined here)*`, and say what it is **not**. A name that enters the tree undefined is quoted back by every later doc as though it were standard vocabulary, and by then nobody can say where it came from. When a coined term outlives this doc — a sibling doc picks it up — it graduates to the glossary and both link there.
- **First person, opinions owned.** "My read", "the thing that surprised me — and my first reading of it was wrong." A design doc with no author viewpoint is a spec, and worse for it.
- **Present tense, concrete nouns, real numbers.**
- **Evidence is dated.** "Verified against the code 2026-08-12" — claims about what exists carry file:line anchors and a check date, not vibes.
- **Diagrams:** Use Mermaid (`flowchart`, `sequenceDiagram`, `stateDiagram-v2`) for architecture, lifecycle flows, and protocols. Inline `<svg>` needs Vantage 0.8 or later and a `<!-- vantage: fallback -->` block (see **`vantage-docs`**); for a doc read mostly on GitHub, commit the drawing as a file and embed it with `![alt](diagram.svg)`.
- **Tables** for comparisons: alternatives, risk/mitigation, responsibility maps, rule contrasts, and Decision Ledgers.
- **Alerts:** Use GitHub/Vantage callouts (`> [!NOTE]`, `> [!WARNING]`, etc.) for critical asides and preserved traps.
- Relative markdown links with backticked filenames. Internal references — a section number, an open-question id, a filename — are links, never bare prose.

## Quality checklist

- [ ] The header orients rather than contains: **In short** is one or two sentences stating a claim, architecture leads, no build inventory, whole block inside one screen
- [ ] No walls of text: enumerations are lists, comparisons are tables, no paragraph past ~6 lines that should have been either
- [ ] Implementation material lives in the companion seed, not here; every seed entry is something the design work surfaced (nothing was read to fill it), entries resting on open questions name them, and the seed is linked in **Reads with:**
- [ ] `stage` holds one word from [the owed vocabulary](#status--the-word-names-what-is-owed) or the repository's vocabulary; prose carries its required stamp and evidence, not a duplicated lifecycle word; checked against the tree
- [ ] A `stage: BUILT` claim carries `MEASURED:` or `UNMEASURED:`, and says which honestly
- [ ] **Needs your ruling** names exactly the live `💬` ids, or **None** with none live
- [ ] Frontmatter `status:` is one of Vantage's four and answers the other question; `accepted` verified to have zero unanswered questions, including blocked ones, and `planning-actions: none` is not copied onto an unbuilt `DECIDED` doc unless intentionally opting out of `tillr item sync` and Vantage *Ready to build*
- [ ] `BUILT` with no question left in question form was named as a graduation candidate, not left to a later review
- [ ] Altitude holds: components/algorithms/invariants, and no per-file edit plans; that material is in the companion seed
- [ ] The plan's ownership is stated: the designer seeds it and never completes it, and the planner completes it only once `status: accepted` with no question open
- [ ] Completeness holds: degenerate inputs, failure paths, ordering, defaults with units, triggers, pre-existing state, one-writer rules, and observable done-conditions are all stated
- [ ] Every question an implementer must answer is answered, opened as an `OQ-N`, or explicitly delegated — none left silent
- [ ] Claims about existing code carry file:line evidence
- [ ] A negative-space section says what this does NOT cover
- [ ] Alternatives considered, each with an explicit verdict
- [ ] Live Open Questions have status emoji (💬), stable ID, bold title, a setup story, lettered options (when options are listed), a leaning that references the recommended option by letter (e.g. `A (...) — ...`), empty Answer blockquote, and a question directive (**`vantage-docs`**) carrying the id and the same leaning text as the prose `_Leaning:_`
- [ ] Every 🔒 and ✅ question has a `question` directive, never `oq` (Vantage 0.8.0); `vantage/question-name` reports a wrong name, but no rule reports a missing one
- [ ] Every question opens with the four beats — who and what they have, what they run, what happens today, why that leaves a choice — and its title is the question a user would ask, not the document's framing of it
- [ ] Every option says what the person would see, including the message, refusal or step; no option is a bare label like "Keep D-5"
- [ ] A question proposing a mechanism states how many real cases it serves today, which are known, and how much is unsurveyed
- [ ] No internal id, section number, decision code, coined term or cross-reference in a question's story or options; evidence and deliberation history are in the body
- [ ] Question length is within the repository's limit or `max-words` was proposed — the story was never shortened to fit
- [ ] Every option in Open Questions is lettered (`**A — ...**`, `**B — ...**`) on its own indented bullet with its trade-off; no unlettered options or A/B/C alternatives run together in prose
- [ ] The checker **`vantage-docs`**, *Getting the binary*, names is clean on the doc — in particular every section number, question id and filename in prose is a link (`ref/*`)
- [ ] Settled decisions are compacted into the Decision Ledger + normative body text (with refuted objections preserved as warnings)
- [ ] The ledger's `Built` column was filled by opening the tree, not by reading commit messages
- [ ] Before any compaction, `rg -n 'OQ-[A-Z]*[0-9]'` was run over the **whole repo** — source comments cite these ids and no markdown tool can see them
- [ ] No `✅` question survived the turn it was answered in — every ruling is a ledger row plus body text, and no leaning is versioned
- [ ] The served checkout was updated before downstream work began — a saved update, not merely compaction before the final commit
- [ ] A clarification closed nothing and a partial answer left a narrower question open; a decision was not reported as implemented
- [ ] Every question was checked against sibling docs' Decision Ledgers before it was opened
- [ ] No unfiled question was reported: everything presented to the user as needing a ruling is a numbered question with a directive in a document a roadmap routes; candidates not filed were decided, investigated, recorded as work, or dropped — none appended to the report as extras
- [ ] The audit pass has run since the last substantive edit: negatives re-searched, dated evidence re-read at the current commit
- [ ] The description reads as currently true — corrections are edits, not strata; the only append-only thing is the Decision Ledger, and ⚠ markers appear only inside a deliberately frozen body
- [ ] Every preserved correction passes the trap test and is written forward-facing, about the system rather than about the document
- [ ] Passes the first-time test: the document reads as if the author had known all review feedback, constraints, and rulings from the very first draft — zero conversational residue ("per review", "reviewer pointed out", "as discussed"), no track-changes prose, and all ruling history quarantined in the Decision Ledger
- [ ] Vantage Thread Protocol followed: every reviewer question was answered directly in the thread while the governing document section was rewritten on disk first so a fresh reader would never have the question in the first place; ongoing debate stayed in the thread, never in the document body
- [ ] Narrative and topological forward logic hold: arguments move forward from problem and principles to architecture, every domain term and state input is defined before the first section that consumes it (producer before consumer, zero forward-reference logic puzzles), and comments were not patched on as exceptions to broken upstream premises
- [ ] Nothing framed as a task list the user has to maintain
- [ ] Source metadata is current; roadmap links, question coverage, ordering, and rationale were reviewed in the same commit without copying source state
- [ ] Where this vocabulary now governs a corpus, [the check is in the repository](#land-the-check-in-the-repository) and re-runnable — not only in this skill
