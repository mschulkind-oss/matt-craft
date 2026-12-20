# Test timing and tiers

Make useful measurements easy to obtain during ordinary testing. When a test becomes slow or
hangs, use that evidence to choose the next diagnostic instead of rerunning the whole suite and
hoping. These are worked recommendations; projects choose their tools, grouping, and enforcement.

## When setting up tests

Include lightweight per-test timings and results in the normal test command, alongside readable
terminal output. Prefer the runner's existing structured report over a separate measurement
system. Keep the full diagnostic output and preserve the test process's exit status. Do not pipe
the only test output through `head` or `tail`: that loses evidence and can hide the runner's failure.

A useful local layout is a gitignored directory with one uniquely named directory per run:

```text
.test-metrics/
  <run-id>/
    results.jsonl     # Native runner report; XML or JSON is equally reasonable
    output.log       # Full diagnostic output
    context.json     # Command, commit, environment, exit status, completeness
```

Record enough context to interpret a comparison: command and test selection, commit and whether
the tree was modified, runner/runtime version, machine identity, concurrency settings, and whether
race detection or coverage was enabled. Include total elapsed time; individual test durations do
not account for every compilation, collection, setup, or shutdown cost. Mark cached results as
cached, not fresh measurements. Avoid recording environment secrets.

Prefer bounded local history, for example the last 20 runs, with a byte limit appropriate to the
project. Prune completed runs only; concurrent invocations need separate destinations. Retain
failure evidence needed for an investigation separately before rotation. Exact names, retention,
and report formats are project choices, not an interchange standard or a shared history service.

Logging has a cost. Use existing result events where possible and compare representative runs
with and without recording before claiming the overhead is negligible. Expensive profiling belongs
in an explicitly enabled diagnostic run, not every edit loop.

## Worked runner commands

These examples assume the chosen tools are installed and a unique run directory already exists.
Put the appropriate reporting options in the project's normal test recipe so collecting evidence
does not require remembering a separate performance mode. Adapt flags to the installed version.
The commands below show report generation, not a complete retention or log-capture wrapper.

### Go

[`gotestsum`](https://github.com/gotestyourself/gotestsum#json-file-output) retains the line-delimited
JSON events from `go test -json` while presenting readable output. Its
[slowest-test tool](https://github.com/gotestyourself/gotestsum#finding-and-skipping-slow-tests)
reads that same report:

```bash
gotestsum --jsonfile "$run_dir/results.jsonl" -- -race -timeout 5m ./...
gotestsum tool slowest --jsonfile "$run_dir/results.jsonl" --num 20
```

The timeout shown is an example per-test-binary limit, not a deadline for the whole command.
Choose limits for the project's tests. Without gotestsum, `go test -json` provides the native
stream; preserve it and the exit status rather than installing an entire metrics platform.

For focused diagnosis, [Go's testing flags](https://pkg.go.dev/cmd/go#hdr-Testing_flags) include
`-run`, `-count=1` to avoid reusing cached test results, and CPU, block, and mutex profiles.
CPU profiles show where CPU time is spent; block and mutex profiles help locate synchronization
waits. Use these on a selected package when the question warrants them. A timeout can provide
stack traces; an unfinished start event identifies a candidate to investigate, not proof of the
cause. Parallel tests may be paused or waiting for another test to finish.

### Python

[pytest](https://docs.pytest.org/en/stable/how-to/usage.html#profiling-test-execution-duration)
can print slow durations, while its
[JUnit XML report](https://docs.pytest.org/en/stable/how-to/output.html#creating-junitxml-format-files)
retains per-test results and elapsed time without a reporting plugin:

```bash
pytest --durations=0 --durations-min=0 --junit-xml="$run_dir/results.xml"
```

By default the XML duration includes setup and teardown; keep that distinction when comparing
it with the separate duration entries printed in the terminal. For diagnosis, select a test or
subset and increase verbosity to see which test is running. pytest's
[fault handler](https://docs.pytest.org/en/stable/how-to/failures.html#fault-handler) can dump
thread stacks after a configured delay on supported platforms:

```bash
pytest -vv -o faulthandler_timeout=30 path/to/test_module.py
```

That delay requests a diagnostic dump, not termination. If termination is needed, configure an
appropriate runner plugin or outer process deadline and preserve its diagnostic output.

### Node / Web

Vitest's [combined reporters](https://vitest.dev/guide/reporters.html#combining-reporters) keep
human-readable output alongside a JSON report containing test results and durations:

```bash
pnpm exec vitest run --reporter=default --reporter=json --outputFile="$run_dir/results.json"
```

Use test selection and the installed runner's timeout and profiling options when investigating.
A report written at completion cannot alone identify a test in a process killed before reporting;
retain live progress output and obtain stack or process diagnostics as appropriate.

## When investigating tests

Let the symptom determine the next measurement. The following are examples, not a prescribed
sequence or a reporting checklist:

| Question | Useful evidence or experiment |
| :--- | :--- |
| Which completed tests took time? | Read the saved durations; inspect setup/teardown separately when available. |
| Why did the command take much longer than the tests? | Measure compilation, collection, fixtures, and cleanup; compare total elapsed time with the report. Parallel test durations are not additive wall time. |
| Which tests were unfinished when execution stopped? | Correlate start and completion events or live progress output; retain timeout stacks and mark the run incomplete. An absent result is not a pass or zero duration. |
| Is time spent computing or waiting? | Compare CPU time with elapsed time, then use a CPU profile, thread stacks, or synchronization diagnostics suited to the suspected wait. |
| Is another process or shared resource responsible? | Inspect resource use and concurrent runs; change concurrency deliberately while keeping the selected tests and other settings comparable. |
| Did a change improve performance? | Repeat the relevant measurement with comparable selection, runtime, instrumentation, cache conditions, and concurrency. Keep the original failure evidence. |

Same-machine history reduces one source of variation; contention, power settings, caches, and
background work still matter. Do not rank unlike machines by raw duration or infer a regression
from a single noisy sample. Results history can expose inconsistent outcomes, but a later pass
does not repair an earlier failure or automatically establish its cause.

## Suggested test groups

A **test tier** is a project-defined group chosen for its dependencies, cost, and place in the
feedback loop. It is not a universal ranking of test quality. These names and numbers are
illustrative targets, adjustable by the project:

| Group | Typical scope | Example timing target | Useful place in the loop |
| :--- | :--- | :--- | :--- |
| Fast | Isolated logic with controlled dependencies; no external network or deliberate sleeps. | Under 100 ms per test; around 10 seconds for the group. | Frequent targeted checks while editing. |
| Standard | Local integration using temporary files, databases, or in-process services. | Under 1 second per test; around 60 seconds for the group. | The local verification gate before landing. |
| Slow | End-to-end behavior, large fixtures, or real services. | A project-specific limit with a reason for the cost. | Explicit local runs and appropriate CI or scheduled coverage. |

Use the runner's grouping mechanisms where helpful: explicit short-mode checks or build tags in
Go, registered pytest markers, or Vitest projects. Names and flags do not classify tests by
themselves. Keep the commands and coverage relationship understandable, including whether the
standard command also runs fast tests and where slow coverage actually runs.

Before moving a test out of the edit loop, investigate avoidable cost: inject a controllable clock
rather than sleep, isolate test-owned resources, replace unnecessary external I/O at the boundary,
and separate a small behavior check from a genuinely large integration scenario. Preserve tests
of real effects where those effects matter. Moving a test to a slower group must not silently
remove required coverage or hide a regression.

Projects may warn or enforce selected budgets once measurements justify them. There is no
portfolio-wide hard failure threshold, automatic source rewrite to skip slow tests, or required
list of slow tests in every commit or pull request. Surface timing findings when they explain the
problem or the change. Give agents accessible reports and diagnostic tools, then use judgment.

## Wall-time budgets, two-plane enforcement, and CI trends

1. **Two-plane budget discipline:** Block pre-merge only on deterministic structural anti-patterns (arbitrary sleeps, redundant per-test binary builds, missing parallelism). Treat wall-time and CPU budgets as rolling-window drift signals — and avoid tight mid-run hard timeouts that kill a test run before it finishes recording diagnostic timing data. Let the run complete, save its timing report, and flag or fail post-run when it exceeds a threshold or regresses over a rolling window.
2. **Wall time alongside CPU time:** Record process CPU time (`user+sys` via `time`, `getrusage`, or cgroup counters) alongside elapsed wall time so host contention does not masquerade as slow code and waits or I/O do not masquerade as CPU burn.
3. **No-cheating optimization rule:** Measure 3× before and after with a warm build cache and bypassed test cache (such as `-count=1`). Never "optimize" verification cost by dropping race detection, shrinking coverage, or skipping build-variant checks.
4. **Mine CI duration trends:** Use main-branch CI job and step durations (`completed_at - started_at`, excluding runner queue wait) as a cleaner longitudinal baseline than noisy developer laptops, tracking rolling p50 and p95 across commits to catch gradual suite bloat early.
