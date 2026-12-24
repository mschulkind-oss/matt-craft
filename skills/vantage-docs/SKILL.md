---
name: vantage-docs
description: Use when authoring, formatting, reviewing, or render-verifying Markdown documentation for Vantage and GitHub.
---

# Vantage Documentation Style Guide

Formatting rules and standards for writing Markdown documentation rendered in **Vantage** (and GitHub).

Vantage renders Markdown with full GitHub Flavored Markdown (GFM) fidelity, KaTeX math, client-side Mermaid diagrams, frontmatter metadata cards, and live reload. Writing docs to this standard ensures they are scannable, beautifully rendered, and semantically structured.

[§1](#1-formatting) points at the formatting conventions — it does not restate them. [§2](#2-open-questions--decision-ledgers) and [§3](#3-defined-terms) are the substantive conventions every doc in the tree follows regardless of kind: how decisions are recorded, and how terms are defined. [§4](#4-vantage-check--read-it-first-run-it-last) is the tool, and it bookends the work:

> [!IMPORTANT]
> **Before writing** — run `style-guide` with the checker [Getting the binary](#getting-the-binary) names (usually `uvx vantage-check style-guide`) and read what it prints: the conventions of that checker's release, straight from the renderer's own source, whose first line names the release from 0.8.0. If no checker can run, read [`references/style-guide.md`](references/style-guide.md) instead, 0.8.0's published guide shipped with this skill, and say so in your hand-off.
>
> **After writing** — run the review payload's command exactly as written when there is one, otherwise the checker [Getting the binary](#getting-the-binary) names. Fix findings about the document, not findings that only show the checker is older than it. An exit `2` is never a reason to weaken `.vantage.toml` ([Reading the result](#reading-the-result)).

## When to use this skill
- Formatting or authoring any documentation (`docs/design/`, `docs/research/`, `user-stories/`, `roadmap.md`, RFCs).
- Referencing rules for relative links, line anchors, math delimiters, frontmatter, diagrams, and callouts.
- Reviewing or cleaning up existing Markdown files for readability.
- Starting a document: read `uvx vantage-check style-guide` first ([§4](#4-vantage-check--read-it-first-run-it-last)).
- Verifying that a document actually renders before delivering it ([§4](#4-vantage-check--read-it-first-run-it-last)).

---

## 1. Formatting

**The formatting conventions are not restated here.** They live in one place that moves with the renderer:

| Source | When |
| :--- | :--- |
| `uvx vantage-check style-guide` | When it runs, with the command [Getting the binary](#getting-the-binary) selects. Generated from the renderer's own module, so it is correct for **that checker's release**, not necessarily the viewer your readers run. |
| [`references/style-guide.md`](references/style-guide.md) | When no checker can run. Published 0.8.0 output, its first line included. |

That covers document structure, relative links and line anchors, frontmatter, Mermaid, code and diff fences, callouts, tables, task lists, the `$$...$$` math rule, Vantage's `<!-- vantage: … -->` directives, and the reserved `vantage:` frontmatter key. From Vantage 0.8.0 it also covers planning keys and roadmaps, inline SVG and its fallback block, and the reserved `target` key.

> [!NOTE]
> This section used to restate the whole guide, and the restatement had already
> drifted: it was missing the rule that nothing may sit above the opening `---`,
> the entire `<!-- vantage: … -->` directive vocabulary was absent, and the
> Mermaid paragraph still advertised a feature the renderer had replaced. Two
> statements of one convention is the failure [§3](#3-defined-terms) is about. Do not restore it —
> if something here is missing, the fix is upstream in the guide the command
> prints, and this file picks it up for free.

### Writing rules and planning ownership

The renderer defines syntax; these rules define how we write:

- **Vertical space over density:** give context room to breathe with lists and line breaks.
- **Rewritten to the first-time state:** when revising a document after review or
  discussion, update it to the state it would have been in if the author knew the new
  context from the beginning. Never accrete review commentary, conversational logs,
  or track-changes prose into the body; preserve narrative forward logic.
- **Section size limits:** move sections longer than several formatted paragraphs to a
  dedicated document and link them.
- **One home per planning fact:** source documents own `status`, `stage`, `next`, and
  `depends-on` as top-level frontmatter, never under `vantage:`. The roadmap owns relative
  priority and its rationale, not copied counts or state. Vantage derives the rest — the
  badge beside each link, the one-line *Referenced by* under a document's frontmatter card,
  and the planning page (`g p`, at `/.vantage/planning`) — so never hand-maintain a
  backlinks list, a status table, or a list of questions awaiting a ruling, except
  **`design-doc`**'s checked **Needs your ruling** header for plain-Markdown readers. See
  **`roadmap`** for the portable annotated-list shape and **`design-doc`** for the stage
  vocabulary.
- **Two axes:** `status` says whether the argument is closed (`draft`, `in-review`,
  `accepted`, `deprecated`); `stage` says what the document owes someone, in the repo's
  vocabulary. Put neither genre words nor lifecycle stages in `status`. Keep prose
  `**Status:**` lines for dates, reasons, and evidence, not a second copy of `stage`.
- **Renderer-independent content:** headings, descriptive links, ordering reasons, visible
  question markers, and body text must stand without Vantage badges or comments. A static
  export and GitHub have no planning badges; do not compensate with copied status tables.
  A capability older renderers lack gets a fallback they show: inline `<svg>` needs
  Vantage 0.8 or later. Name it with `aria-label`, never `<title>` or `<desc>`, and put
  `<!-- vantage: fallback -->` after it, above a block explaining the drawing.
  No rule reports a drawing without one. Prefer an embedded SVG file for GitHub.

Vantage needs no enabling step; `.vantage.toml` is optional. **`roadmap`**, *Vantage
integration*, owns stage-role effects, dependencies, roadmap discovery/pinning, routing,
and the planning index. **`design-doc`** owns repository stage words and their mapping.
Do not mark unfinished work `done`: it removes every planning contribution without warning.

> [!NOTE]
> **Wrap release-note prose like the rest of the file.** GitHub turns each newline in a release body into a line break, so `publish.yml` runs `changelog-section.sh --unwrap` to join each paragraph and list item onto one line. Do not write long lines to compensate, and do not use a bare newline to force a break — that gets joined too. A break that must survive needs two trailing spaces or a `\`.

---

## 2. Open Questions & Decision Ledgers
The **`design-doc`** skill owns the question scaffold, emoji legend, answering protocol, and compaction. **`vantage-docs`**, *Open Questions & Decision Ledgers*, owns directive syntax and checks; **`roadmap`**, *Vantage integration*, owns planning-tool behavior and routing.

Apply that scaffold to every question. This section owns the renderer contract as of
Vantage 0.8.0:
- **Every question carries a directive until compaction, and the name to write is
  `question`, whatever its marker.**
  - **On an open question** (💬, 💬 🤷 or unmarked):
    `<!-- vantage: question id=OQ-N leaning="…" -->`. The `leaning` restates the visible
    `_Leaning:_` in the same words, including a preference or honest uncertainty; that text
    is what **Take this leaning** files. With no leaning yet, write the id alone; the button
    then files the literal "Take the stated leaning."
  - **Changing the marker changes nothing else.** Mark a question 🔒 or ✅ and leave its
    directive as it is: no viewer offers a leaning on a question that is not open, so one
    left from when it was open does no harm. A question that starts out 🔒 with no leaning
    takes the id alone: `<!-- vantage: question id=OQ-N -->`.
  - **`oq` is the deprecated name, and Vantage reads it forever** (`vantage/oq-deprecated`,
    a warning). Leave an existing `oq` on an open question unless the human says every
    reader is on Vantage 0.8 or later; then rename it, keys unchanged. **Never `oq` on a 🔒
    or ✅ question** (`vantage/question-name`, an error): every Vantage before 0.8 offers the
    one-click button on every `oq`, so rename it to `question` in the edit that changes the
    marker.
  - **A repository whose readers are still on 0.7 keeps `oq` on open questions**, new ones
    included, because 0.7 drops `question` whole and with it the one-click answer. It says
    so by turning the warning off: `"vantage/oq-deprecated" = "off"` under `[check.rules]`
    in `.vantage.toml`. That line is the human's call; never add or remove it yourself.
- Indent the directive into the list item, on a line of its own directly above the
  `_Leaning:_` paragraph (or another of its paragraphs when it states no leaning), with blank
  lines around it; a trailing directive attaches to nothing (`vantage/orphan`). Write every
  question as a list item: outside a list, a question runs from its directive's block to the
  next heading, rule or question, so prose before then is read as part of it, and the
  directive goes above the bold title.
- A directive is more than a button: both names declare the question and give it its
  case-sensitive anchor, and a question with neither does not exist to the index, badges,
  or planning page. A green check is not proof all questions exist. Take the non-existence literally, in chat as much as in the index: a design decision that was never written into a document with a directive — or whose document no roadmap routes (**`roadmap`** owns routing; **`design-doc`**, *Phase 1*, owns the filing rule) — is not a question, so never report it alongside the filed ones as an extra awaiting a ruling. File it properly or do not raise it as a question at all.
- A checker that reports `question` as `vantage/unknown-name` is older than 0.8.0: keep the
  directive and run a current one ([Getting the binary](#getting-the-binary)).

> [!IMPORTANT]
> **Four parts of that scaffolding are checked at error severity, and three at warning (which `--strict` fails).** The matching 0.8.0 style guide ([§1](#1-formatting)) describes them; what they cost you here:
>
> - **The directive is not optional, and only one case of it is checked.** A 💬 question in a list item, with an `OQ-` id, a `_Leaning:_` line and no directive, renders with nothing for the reviewer to click — `vantage/oq-missing`. A 🔒 or ✅ question, or a 💬 one with no leaning yet, that lacks a directive gets **no finding at all**, and does not exist to the planning index: no badge count, no planning-page card, no *Not on a roadmap* entry. Check those by eye. Its `leaning` value restates the leaning in words and is never `"Yes"`: that text *is* the review comment the next agent reads, and nobody remembers which button was pressed.
> - **The id is the question's anchor now**, so its shape is checked (`vantage/oq-id-format`) and so is uniqueness within the document, across `oq` and `question` (`vantage/oq-id-duplicate`). A malformed or duplicated one silently goes nowhere.
> - **No `oq` on a 🔒 or ✅ question** — `vantage/question-name` (0.8.0): an `oq` on a 🔒 or ✅ question, or either name below a 🔒/✅ bold title outside a list, where it lands on the next block and the question reads as open. Put it above the title outside a list.
> - **Question text stays short** — `planning/question-length` (0.8.0) warns past 120 words, excluding the `_Leaning:_` paragraph and anything from `**Answer:**` on; `--strict` fails it. **`design-doc`**, *Write the question as a walkthrough*, owns the shape: a setup story, then options that say what the person would see. The story stays; ids, cross-references and deliberation history are what make a question long, and they belong in the body. That 120-word default was measured on id-shaped questions, so a question written this way often runs past it — see [Fix the document, not the rule](#fix-the-document-not-the-rule) before shortening anything.
> - **The leaning is a paragraph of its own** — `vantage/question-layout` (0.8.0, a warning): a `_Leaning:_` run into other text, which neither the page nor the planning card can lay out as the leaning.
> - **`oq` is deprecated** — `vantage/oq-deprecated` (0.8.0, a warning) on every `oq` that `question-name` does not report. Rename one only as the directive rule above says.
> - **Every reference to a question, a section or a file is a link** — `ref/unlinked-oq`, `ref/unlinked-section`, `ref/unlinked-file`. See below.

```markdown
1. 💬 **OQ-9: Should a PR sent back for a fix rejoin the review queue at the back?**

   Priya's PR is in review when a reviewer sends it back for a fix; she pushes the
   fix an hour later, and two other PRs merged while hers was out. Today her PR
   rejoins at its old position, so the next reviewer reads a diff that no longer
   matches `main`. Re-checking costs a reviewer a turn, and dropping to the back
   costs Priya a day.

   - **A — Back of the queue.** Priya waits behind everything opened since. The
     reviewer always reads the fix against the `main` it will merge into.
   - **B — Keep its position.** Priya's fix is reviewed within the hour, but the
     reviewer may be reading it against a `main` that moved.

   <!-- vantage: question id=OQ-9 leaning="A (Back of the queue) — the fix might interact with what merged while it was out." -->

   _Leaning:_ A (Back of the queue) — the fix might interact with what merged while it was out.

   **Answer:**
   > _(empty — fill in when decided)_

2. 🔒 **OQ-10: How large is the retry budget?**

   <!-- vantage: question id=OQ-10 -->

   Waits on the load test, so there is no leaning to state yet.
```

The id is `OQ`, a hyphen, an optional short uppercase prefix, then digits:

```text
OQ-9      valid        OQ-foo   no — the prefix is uppercase
OQ-TP6    valid        OQ-tp6   no
OQ-A03    valid        OQ6      not a reference at all — the hyphen is the convention
```

The prefix is what keeps ids distinct once two documents reference each other's questions; use one in both whenever they do.

### Compaction and references

**`design-doc`** owns same-turn answering and compaction, and the fuller authoring procedure. Use its five-column ledger:
`| ID | Ruling / Decision | Date | Settled in | Built |`. Fill `Built` from the tree;
*Settled in* is a section link, not a bare number. A bare id is permitted only in a table
whose first column is exactly `ID`; that row also preserves a compacted dependency id.

**A ruling lives in saved Markdown, and only there.** A review comment, an agent reply, or a
brief is not a substitute: a reply alone leaves the question unchanged and still needing the
human, because Vantage derives planning state from the saved document. Record the ruling in
the checkout Vantage serves *before* downstream work starts on it — the canonical style
guide's **Record rulings before downstream work** section ([§1](#1-formatting) says how to
read the served guide), with **`design-doc`**, *Answering Protocol*, for the authoring steps.

Compaction deletes the directive and therefore its case-sensitive question anchor.
Repoint inbound Markdown links to `#decision-ledger` in the same saved update that
compacts (and the same commit), including roadmap links; a ledger link routes nothing.
Keep a `depends-on` question fragment
unchanged if its id remains in a ledger row; see **`roadmap`** for dependency semantics.

Before compacting, search the **whole repository**, not only docs:

```console
$ rg -n 'OQ-[A-Z]*[0-9]'    # source comments, tests, tickets, and docs
```

Question ids in source comments are invisible to Markdown tools. Run document checks
on every referring file too; an unpassed file is not checked. Never assume a clean check
proves source citations survived.

### A reference is a link, or it is a lie

An `OQ-` id, a `§N` section number and a filename all read like pointers. Written as bare prose none of them can be followed, and none can be checked — which is exactly why a stale one is never caught. The 💬 ids in particular outlive the questions they name.

```markdown
[OQ-4](#OQ-4)                              a question in flight — the directive's id
                                           is the anchor, verbatim and case-sensitive
[OQ-TP4](../design/trust-paths.md#OQ-TP4)  a question in another document — prefix the
                                           ids in BOTH, so a bare number can't be ambiguous
[OQ-4](./api.md#decision-ledger)           a question after compaction — the directive is
                                           gone, so the ledger is the honest target
[§4.1](#41-the-anchor)                     a section — checked against the heading the
                                           number names, not merely that it resolves
[agent-cli.md](./agent-cli.md)             a file beside the document — resolved
                                           doc-relative, against the file the token names
```

Three consequences worth knowing before the checker tells you:

- **A specimen is not a reference.** An id in a template, a filename in a command, a `§N` in an example — put it in a fenced block, which these rules never read. Prose and inline code are read; fences are not.
- **The link is checked against what the reference *names*,** not merely that it resolves. A section number linked to a different heading, or a filename linked to a different file, is a finding.
- **On a roadmap, the target also decides routing.** A badge does not prove a heading link routes questions. See **`roadmap`**, *Vantage integration*, for the exact rules and multi-roadmap selection.

---

## 3. Defined Terms

Aspire to the standard a contract is held to: **a reader must never have to guess what a word means, and must never have to accept a word on authority.** Every term of art in a doc is either defined where it is used or linked to where it is defined.

### The failure this prevents

**Orphan jargon** *(coined here)* — a term that entered the tree without a definition, got reused because it sounded authoritative, and now several documents depend on a word whose meaning nobody can state and whose origin nobody can name. It is worse than vagueness, because it is vagueness wearing a lab coat: the reader assumes the precision exists somewhere and that the gap is in their own knowledge.

### The rule

Every term of art has exactly one of three provenances, and the doc says which:

1. **Standard in the field** → link a stable external reference the reader can actually open. Not "as is well known," not a bare name-drop.
2. **Ours, defined elsewhere** → link the glossary, or the doc that owns the term.
3. **Coined here** → say so, in as many words: **Term** *(coined here)*.

Coining is entirely legitimate — a project that names its own concepts is thinking clearly. **Silent** coining is the failure. An invented term that is never marked as invented reads to every later reader as standard vocabulary they are expected to already know, and that is exactly how a word ends up in five documents with no origin.

### The "when pressed" test

Before using a term of art, be able to answer three questions **without opening the code**:

- What does it mean, in one sentence?
- Where did it come from — field-standard, our glossary, or coined right here?
- What is the nearest thing it is *not*?

Fail any of the three and you do not have a term, you have a placeholder. Define it now, or write the plain words instead.

**The substitution test.** Replace every defined term in a passage with its definition. The prose
must still parse, and must still claim exactly what it claimed. Where it stops doing so, the
definition is incomplete or the term was carrying meaning the definition does not state — see
**`engineering-principles`**, `definitions-survive-substitution`.

### Code is never the definition

> [!IMPORTANT]
> Never answer "what does this term mean?" with a pointer to an implementation — not a function, not a type, not a file, and never a line number.

Three reasons. It **answers the wrong question**: a symbol tells you where an implementation lives, not what the concept means or why it exists, so the reader has to reverse-engineer the definition out of the behavior — the exact labor the doc existed to save. It is **circular**: the doc's job is to explain the code, so pointing back at the code closes a loop with no meaning inside it. And it **rots**: implementations move, and a definition that moved is a definition that is gone.

Naming a package or type as *where the thing lives* remains good practice. That is an anchor, not a definition. A doc may do both; it must not mistake one for the other.

### One term, one meaning

The other half of the standard, and the more commonly broken half:

- **One concept, one word, every time.** A contract never alternates "the Buyer" and "the Purchaser"; docs routinely write "the broker," "the daemon," and "the approval service" for one thing and leave the reader to work out whether three things exist. Synonym variation is a virtue in prose and a defect in reference writing. Consistency beats elegance.
- **One word, one concept.** If *session* means both the transport connection and the user's login, one of them needs a different word — and the doc picks which.

### Prefer the plain word

**The delete test.** Delete the concept — the page, the layer, the abstraction, the field — and
name what breaks. If nothing breaks, it had no consumer, and its presence was a decision nobody
made — see **`engineering-principles`**, `definitions-survive-substitution`.

The goal is **less undefined jargon, not more defined jargon.** A term of art earns its place only by being *more precise* than the plain phrase — never by being shorter, and never by sounding more serious.

The definition requirement is a deliberate tax: if writing the definition feels like more work than the term is worth, that is the answer, and the plain words were always available.

### The shape of a definition

Say what it is, say what it excludes, name its origin. A definition without an exclusion is half a definition — it is the "for the avoidance of doubt" clause, and it is where the reader's actual confusion lives.

```markdown
**Loophole** — a host capability deliberately exposed into a jail through a
mediated, audited channel. Not a sandbox escape (that is a bug, and undeclared)
and not a plain network route (that carries no policy). From the `yolo-jail`
tool, which coined it 2026-04-18 (`11689cef`) replacing its own earlier
"modules"/"host_services"; adopted here 2026-05-13.
```

> [!NOTE]
> That example is real, and it was wrong the first time this section was
> written: the origin line said *"Coined here."* An audit traced the term to
> `yolo-jail`, a month earlier. The plausible-sounding provenance is the exact
> failure this section exists to prevent, and it is easy to commit while
> writing the rule against it. Run the archaeology; do not reconstruct it from
> memory.

### The glossary

`docs/glossary.md`, one per repo, alphabetical, one entry per term: the definition, the exclusion, and an **Origin** line.

**When a term graduates into it:** define a term inline at first use; the moment a *second* document needs it, move it to the glossary and have both docs link there. That trigger keeps single-use terms out of the glossary and stops one term acquiring two slightly different definitions in two places — which is the failure mode a glossary exists to prevent.

Two housekeeping rules:

- **The Origin line is mandatory**, and it is the point of the whole entry. A term whose provenance nobody knows is then *visibly* missing its origin — the gap sits in the artifact where the next reader trips over it, instead of in someone's memory where it never surfaces.
- **An entry nothing links to is dead.** Delete it; the term left the vocabulary.

> [!NOTE]
> Only half of this is mechanically checkable. Whether a glossary link resolves, and whether an entry carries an Origin line, are exact checks worth wiring into CI. Whether a word *is* a term of art is judgment, and the "when pressed" test above is the prompt for exercising it.

---

## 4. `vantage-check` — read it first, run it last

`vantage-check` ships with Vantage (new in v0.5.4) and does two things, one at each end of writing a document. It runs entirely offline against files on disk — no Vantage server, no port, no network — and it never rewrites your documents.

```bash
uvx vantage-check style-guide             # BEFORE writing: the canonical conventions
uvx vantage-check docs/design/api.md      # AFTER writing: does this actually render?
uvx vantage-check docs/ userguide/        # directories, walked for .md and .markdown
uvx vantage-check help                    # commands, options, and every rule id
uvx vantage-check index                   # the planning index (0.8.0 and later)
```

`check` is the default command, so a bare path list runs it. With **no arguments at all it prints help rather than checking anything** — always pass a path.

### Planning index

`index` and the `planning/*` rules arrived in Vantage 0.8.0, with `--roadmap <path>` to
choose among several roadmaps and `--request` to print the agent request the planning page
copies. **`roadmap`**, *Vantage integration*, owns discovery, pinning, root selection, index
exit codes, and the manual fallback. A checker older than 0.8.0 (a pin, or a `PATH` binary)
reads `index` as a path (`no such file or directory: index`, exit 2): report the planning
checks as not run rather than calling it an empty index. To check a file or directory named
`index`, write `./index`.

### Before writing: `style-guide`

**Run `style-guide` with the checker [Getting the binary](#getting-the-binary) names and read the output before writing or editing a Vantage document.** It is not a summary of this skill and not an optional extra: it is the conventions as the renderer itself states them, generated from the same source the viewer uses, so it is correct for the checker's own release, which its first line names from 0.8.0, not necessarily the viewer your readers run.

Three reasons it is a step and not a formality:

- **This skill is a copy, and copies lag.** The printed guide wins. Restated conventions name their release; a checker older than that release neither teaches nor checks them.
- **The newest release is the right one, even for older readers.** Released notation keeps its meaning; newer capabilities use a fallback older viewers show. Pin only where the repository does ([Getting the binary](#getting-the-binary)). Inside the Vantage repository itself, use its checkout build (`just cli`). Never claim an older checker verified behavior it predates.
- **Some of it you cannot check by eye.** Vantage's `<!-- vantage: … -->` directives (`section` and `block`, from 0.8.0 `question` and `fallback`, and the deprecated `oq`, with their closed vocabulary of tones and badges) and the reserved `vantage:` frontmatter key are *silently inert* when wrong — nothing breaks, and nothing styles either. Reading the vocabulary first is the cheap way to get them right; `check`'s `vantage/*` rules are the only way to find out afterwards.

If no checker can run, read [`references/style-guide.md`](references/style-guide.md), 0.8.0's published guide shipped inside the skill for offline use, and say so in your hand-off. Regenerate it only from a published release's `style-guide` output, its first line included. Never paste an unreleased build's guide into a repository's instructions.

### After writing: `check`

Run it on every document you write or edit, before handing the work back. The style guide tells you how to write; `check` verifies the result against the real render pipeline. They are the two halves of one contract.

### Getting the binary

| If | Then |
| :--- | :--- |
| A Vantage review payload or a planning-page agent request names a command | Run it **exactly as written**, from the repository root. From 0.8.0 a released viewer prefixes it with `VANTAGE_VIEWER=<release>`, its own release: no checker reads it yet, and it is not a pin |
| The repository pins a checker (its `AGENTS.md`, matching its CI) | Run that pin, for `check` and `style-guide` alike |
| Otherwise, `uvx` is available (the usual case) | Bare `uvx vantage-check <path>`, the newest release. A release never gives existing notation a new meaning, so its notation is safe for readers on older viewers; never pin the checker to the viewer's version (`vantage --version` names that) |
| Only a `vantage-check` on `PATH` | Run it, after `vantage-check version`: it is whatever release was installed, and `uvx` never looks at `PATH` |
| None of these | Skip the check and **say so in your hand-off**, naming the files you could not verify |

It is a quality gate, not a delivery dependency: a missing checker never blocks delivery, and
neither does an exit `2` — deliver, and leave `.vantage.toml` as it is. A *silent* skip is the
thing that is not acceptable.

**A checker older than the document is not a finding about the document.** The conventions
these skills teach are Vantage 0.8.0's. A checker before 0.8.0 (a pin, or a `PATH` binary)
reads `index` as a path, runs no `planning/*` rule, reports `question` and `fallback` as
`vantage/unknown-name`, and exits 2 on a `.vantage.toml` that names a rule it does not know,
`"vantage/oq-deprecated" = "off"` included. Never rename a `question` to `oq`, delete a
directive, or edit `.vantage.toml` to satisfy it: run a current checker, or report what it
could not check. Inside a Vantage checkout, `just cli` builds the checkout's own checker at
`packages/vantage-check/dist/vantage-check`.

**Never change `target`.** A top-level `target = "X.Y"` names the oldest Vantage release the
repository's readers use, and only a human edits it. A release checker older than it refuses
(exit `2`) and names the release to run: run that one.

### Reading the result

| Exit | Meaning | What to do |
| :--- | :--- | :--- |
| `0` | Nothing to fix | Done. |
| `1` | Findings that fail the run | Fix them. |
| `2` | Bad arguments, missing paths, invalid known config values, or (from 0.8.0) a `target` newer than the checker | Fix the invocation or a value you wrote yourself. Never edit `target` or delete a key or rule to satisfy an older checker. Run the newer checker named by the refusal, or deliver with `.vantage.toml` unchanged and the files reported as unverified ([Getting the binary](#getting-the-binary)). |
| `3` | **A check could not run** | The documents were not fully checked, so the result is *unknown*, not clean. Re-run, or report the files as unverified. |

> [!WARNING]
> A `3` is never a pass. It means the checker's own environment broke — a file it
> could not read, a validator it could not start — so it says so on stderr rather
> than blaming your document, and it outranks `1`. An incomplete run reported as a
> clean one is the one outcome worth guarding against.

Findings are sorted by file, then line and column, so two runs over the same tree print the same bytes and one report diffs against the last.

```console
$ uvx vantage-check docs/standards/distribution.md
docs/standards/distribution.md
  38:103  error  link/missing-target  `../projects/waykeeper.md` does not exist (looked for `docs/projects/waykeeper.md`).

✖ 1 error in 1 file checked
```

### Options

| Option | Effect |
| :--- | :--- |
| `--format text\|json` | Output format. Default `text`. JSON keeps `failures` (could-not-check) as a sibling of `findings` (broken), so a consumer cannot confuse the two. |
| `--strict` | Warnings fail the run as well as errors. |
| `-q`, `--quiet` | Drop the summary line. |
| `-j`, `--jobs <n>\|auto` | Threads to check with (default `auto`: one per 12 files, at most 6); `--jobs 1` checks in this thread alone. `VANTAGE_CHECK_JOBS` sets a machine's default. |
| `--color` / `--no-color` | Force colour on or off (default: on when stdout is a terminal). |
| `--config <path>` | Use this `.vantage.toml`. A path that is not there is an error. |
| `--no-config` | Ignore `.vantage.toml`; use the built-in defaults. |
| `--` | Everything after it is a path, not an option. |

> [!NOTE]
> **Paths come first, or name the command.** `vantage-check --format json docs/` exits `2` with *unknown option* — the bare form takes a path list, and an option before the first path is read as the command name. Either put the options after the paths, or say `check` explicitly: `vantage-check check --format json docs/`.

Configuration is optional. A `.vantage.toml` at the **repository root**, never in transient `.vantage/`, can set `check.strict`, `check.exit-code`, rule severities (`"error"`, `"warning"`, `"off"`), rule options (such as `planning/question-length`'s `max-words`), and `[planning]` ([planning ownership](#writing-rules-and-planning-ownership)). A top-level `target` belongs above the first `[table]` and only a human edits it. Invalid known values — wrong types, invalid severities or stage roles, a malformed or misplaced `target` — exit `2`. From 0.8.0, unknown keys, rule ids and rule options instead warn on stderr, are ignored, and never change the exit code, even with `--strict`. Preserve them when a newer checker is required; fix actual typos. Older checkers exit `2` on them. From 0.8.0 the server, too, logs an unknown `[planning]` or `[starred]` key and reads the rest of the file; a server before 0.8.0 ignores the whole file over one in `[starred]`. Add no key Vantage does not document.

### What it checks

Six families from 0.8.0; a checker before it has no `planning/*` or `prose/*` row — and the split is the point:

| Family | The question it answers |
| :--- | :--- |
| `link/*` | Does this relative link, line anchor or section anchor resolve *in this repo*? Leading slashes, `file://` and drive letters, missing targets, `#L42` past end-of-file, and `#section` anchors matching no heading — the last with a `Did you mean …?` suggestion, computed with the renderer's own slugger. |
| `frontmatter/*`, `mermaid/*`, `katex/*`, `render/*` | Do the viewer's own parsers accept this? The checker imports Vantage's render pipeline rather than reimplementing it, so a block fails for exactly the reason the browser would, in that parser's words. `render/pipeline` is the end-to-end backstop. |
| `ref/*` | *Should this have been a link at all?* An `OQ-` id, a `§N` number or a doc-relative filename written as prose ([§2](#2-open-questions--decision-ledgers)). A reference that is not a link cannot go dead, so no other rule can ever notice it went stale — which is the whole point of the family. |
| `planning/*` | Do dependencies resolve and stages match the declared vocabulary? Does a ready/built claim disagree with open questions? Is each question short enough for its card (`question-length`, 120 words)? With the opt-in unrouted rule enabled, does any roadmap reach each open question? |
| `vantage/*` | Is Vantage's own `<!-- vantage: … -->` markup, and the reserved `vantage:` frontmatter key, well-formed? Wrong ones are **silently inert** — no error anywhere — so these rules are the only thing that will ever tell you a directive styled nothing. For questions they also ask: is an `oq` on a 🔒 or ✅ question, or a directive below a 🔒/✅ title outside a list (`question-name`); is an `oq` left that could be `question` (`oq-deprecated`); and is the leaning a paragraph of its own (`question-layout`)? |
| `prose/*` | Does a paragraph run three or more enumerators together, as `(a) … (b) … (c)`, instead of a list (`prose/inline-list`, a warning)? |

Links and directives come from the *parsed* document, never a text search, so `[Doc](/docs/x.md)` inside a code fence is a code sample rather than a finding. A link to a directory is fine: Vantage routes those to a listing.

`uvx vantage-check help` prints every rule id with a one-line summary. Read that list from the version you are running rather than any copy of it — the rules grow.

### Fix the document, not the rule

The temptation on a red run is to switch the rule off in `.vantage.toml`. Don't. Every default-on rule reports something genuinely broken — in the rendered page (a link that goes nowhere, a directive that styles nothing, a frontmatter block that rendered as a horizontal rule and a heading of raw keys), in what an older viewer offers (an `oq` on a question nobody can answer yet), or in the planning facts (a stage outside the declared words, a `depends-on` entry naming nothing, a `ready` or `built` stage over open questions). Silencing the rule hides the breakage, not just the message, and so does re-staging a document to a `done` word to quiet `planning/stage-disagrees`. Do not raise `planning/question-length`'s `max-words` just to pass one long question: move background into the body. The distinction is *background* against *the question*: a setup story and see-it options are the question, and trimming them to fit is the rule hiding the breakage instead of the message. A repository whose questions are consistently story-shaped has outgrown the default rather than written bad questions, and raising `max-words` is then the human's call ([below](#fix-the-document-not-the-rule)). Change severities only when the human asks, and say why in the commit.

The tool documents exceptions of its own, each the human's call. A repository whose readers are still on Vantage 0.7 turns `vantage/oq-deprecated` off, since each `oq` it reports is those readers' one-click answer ([§2](#2-open-questions--decision-ledgers)); the 0.8.0 guide also lets a repository raise `max-words` — the measured default is 120 words, and a repository whose questions carry a setup story routinely needs 150 or more — or turn `planning/question-length` or `vantage/question-layout` off. The other is performance: `vantage/block-split` re-parses the enclosing block per directive, which is quadratic on a long Open Questions list (a 40-question list measures ~171 ms against ~0.3 ms with the rule off). If that ever matters, turning *that* rule off is a considered trade, not a silencing.

### Checking a tree that predates the checker

A repo with a backlog will report dozens of findings that are not yours. **Check the files you touched**, not the whole tree, so the run's output is about your work. Clearing the backlog is its own task — propose it, don't fold it into an unrelated change. One exception: the planning rules report against the document that holds the question, never against the roadmap, so a check of the roadmap alone passes even when your edit left questions elsewhere unrouted. After editing the roadmap, or any document's `stage` or questions, also run `vantage-check index` and read *Not on a roadmap* and *Stage conflict*.

### What it does *not* check

The checker reports broken rendering and supported planning facts. It does not verify:

- prose beyond `prose/inline-list`, structure, or section size ([§1](#1-formatting));
- whether Open Questions have been compacted into a Decision Ledger ([§2](#2-open-questions--decision-ledgers)) — `index` lists a built document under *Ready to graduate* only once they are, but no rule fails on it;
- a missing question directive on a 🔒, ✅, or leaning-less 💬 question; open questions left in a `done`-role document; a stage word written in `status` (reported only when `vantage: status-chip` is set) or repeated in a prose `**Status:**` line; and any `stage` word at all when `[planning.stages]` declares none;
- whether a term of art is defined, or whether glossary entries carry Origin lines ([§3](#3-defined-terms));
- external `https://` links — it never touches the network;
- Mermaid **layout** — diagrams are validated headless, grammar only, so one that parses can still lay out badly;
- general Markdown hygiene — the `markdown/hygiene` family is off by default, because its rules are opinions about Markdown rather than statements about whether Vantage can render the page.

A complete clean run means the checked page renders, not that every planning convention was followed. Everything above in this guide is still yours to get right.
