---
name: prose-style
description: Use when writing or editing any text a human will read, including messages, reports, commit messages, documents, blog drafts, alerts, and handoffs, to keep prose plain, direct, natural, and easy to scan.
---

# Prose style guide for human-facing text

Apply the core rules to every piece of text a person will read. Apply the long-form section when drafting or editing blog posts, essays, and narratives.

## Core rules

1. **Plain words.** Avoid compressed jargon, internal shorthand, and coined labels the reader has not been given; spend extra words to say what actually happens.
   - **Avoid:** `Block overlapping per-fence dispatches in a single tick.`
   - **Write:** `When the loop launches parallel workers, hold back any second task that edits the same directory until the first one finishes.`

2. **Define terms of art.** Define each term of art where you use it or link its definition, and say explicitly when you coin a term.
   - **Avoid:** `The worker failed because the fence leaked.`
   - **Write:** `The worker failed because it wrote outside its fence (the list of directory paths a task is allowed to edit).`

3. **Motivation first.** Explain why the change or finding matters before giving the detail.
   - **Avoid:** `Add a lock file in .cache/sync.lock with a 30-second timeout.`
   - **Write:** `Two sync jobs can overwrite the same index when they run together. Add a lock file with a 30-second timeout so the second job waits its turn.`

4. **Condition before consequence.** Put the condition before the result, left to right, so the reader never holds a long premise waiting for the payoff.
   - **Avoid:** `The build exits with code 2 whenever the cache directory is missing and no fallback mirror is configured.`
   - **Write:** `When the cache directory is missing and no fallback mirror is configured, the build exits with code 2.`

5. **Active voice and plain verbs.** Use active verbs and never make an inanimate object speak ("the log says"); state what is recorded and where.
   - **Avoid:** `The log says the deploy was aborted by the hook.`
   - **Write:** `The pre-push hook aborted the deploy and recorded the failure in the deploy log.`

6. **No noun stacking or dropped "that".** Unpack stacked nouns and keep "that" before a passive verb.
   - **Avoid:** `The cache invalidation policy bounds the encoding already carries are handed to the worker.`
   - **Write:** `The planner passes the worker the cache-invalidation bounds that the encoding already carries.`

7. **Describe a thing by what it does.** Say what an item or change does first, and place any identifier (a hex ID or commit SHA) after the description as a trailing reference.
   - **Avoid:** `Landed 4f8a21c and closed item-4812.`
   - **Write:** `Landed the retry timeout fix (commit 4f8a21c) and closed the lock-contention request (item-4812).`

8. **Lead with what the reader most needs.** Put the answer, the finding, or the decision you are asking for in the first sentence.
   - **Avoid:** `I checked three test logs, compared timestamps, and traced the timeout. Please tell me whether to retry or skip.`
   - **Write:** `Decision needed: retry the stalled build or skip it. Three test logs show the job timed out waiting on the upstream mirror.`

9. **Never call a failure or alarm "expected".** State what failed and why without dismissing it as expected.
   - **Avoid:** `The two red checks on trunk are expected.`
   - **Write:** `Two checks on trunk are failing because the upstream fixture expired; neither failure comes from this change.`

10. **American English.** Use American spelling and punctuation conventions throughout.
    - **Avoid:** `Normalise the colour palette and summarise the behaviour.`
    - **Write:** `Normalize the color palette and summarize the behavior.`

11. **State times in the owner's local time zone.** Convert UTC or server timestamps into the owner's local time zone and label the zone.
    - **Avoid:** `The nightly job stalled at 03:15 UTC.`
    - **Write:** `The nightly job stalled at 10:15 PM EST.`

12. **Keep the human layer and agent layer separate.** Name components and concepts in text for a person; put exact file paths, flags, and commands in a separate section for the implementing agent.
    - **Avoid:** `Update planner/dispatch.go --max-workers=1 so the drain loop stops colliding on viewer/.`
    - **Write:** `Human summary: Hold back parallel workers that touch the same directory. Agent details: enforce the boundary check in planner/dispatch.go and run go test ./planner -run TestDispatch.`

13. **No em-dashes.** Use commas, parentheses, colons, semicolons, or a second sentence instead of em-dashes (`—`).
    - **Avoid:** `The worker stopped—not because of a bug, but because the lock expired.`
    - **Write:** `The worker stopped because the lock expired, not because of a bug.`

14. **No AI buzzwords or significance inflation.** Cut filler hype such as *delve, tapestry, testament, landscape, underscore, pivotal, robust, seamless*, and inflated claims (*"represents a fundamental shift"*).
    - **Avoid:** `This robust, seamless migration underscores our pivotal shift in the deployment landscape.`
    - **Write:** `This migration replaces the manual deploy script with a single CI job.`

15. **No "not X, but Y" contrast loops.** State what something is directly instead of setting up a dramatic foil.
    - **Avoid:** `The lock file is not just a safeguard; it is a coordination boundary.`
    - **Write:** `The lock file prevents two sync jobs from writing to the same index at once.`

16. **No copula-dodging.** Use *is*, *are*, or *has* instead of *"serves as a"*, *"stands as a testament to"*, or *"boasts"*.
    - **Avoid:** `The manifest serves as the single source of truth for installed skills.`
    - **Write:** `The manifest is the source of truth for installed skills.`

17. **No shallow `-ing` participle tails.** Do not tack on summary clauses such as *"...ensuring reliability"* or *"...highlighting the importance of..."*.
    - **Avoid:** `The check runs before every push, ensuring that broken links never reach main.`
    - **Write:** `The pre-push check rejects broken links before they reach main.`

18. **No forced rule-of-three lists.** Use the exact number of items that exist (one, two, or four) rather than padding descriptions into triplets.
    - **Avoid:** `The parser is fast, reliable, and maintainable.`
    - **Write:** `The parser runs in 12 ms and shares one code path with the validator.`

19. **No theatrical openers, formulaic closers, or chatbot wrappers.** Cut throat-clearing (*"Here's the thing:"*, *"The truth is,"*), generic wrap-ups (*"Challenges remain, but..."*), and conversational leftovers (*"Sure, here is..."*).
    - **Avoid:** `Here's the thing: caching is hard, and challenges remain as the codebase grows.`
    - **Write:** `Cache invalidation breaks when two writers share the same directory.`

## Long-form and editorial prose

Apply these rules when writing or editing blog posts, essays, and narratives (do not let them override the front-loaded structure of alerts, handoffs, or reports):

1. **Vary sentence length.** Mix short, direct sentences with longer explanatory ones instead of writing every sentence at the same medium length.
2. **Show facts instead of labeling importance or emotion.** Replace *"critically important"* or *"fraught with tension"* with the concrete consequence, number, or quote.
3. **Use direct address or concrete actors.** Write *"you"* or name the person or system instead of distant phrasing like *"one often finds"* or *"developers tend to"*.
