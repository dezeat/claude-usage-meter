# Clean-room brief: a usage meter for Claude Code in Go

- **Status:** draft
- **Date:** 2026-12-06
- **Spec level:** spec-anchored. This brief stays the source of truth through
  v1; afterwards it evolves by explicit deltas (added / modified / removed).
- **Scope:** a Go reimplementation built from outcomes and first principles, not
  a port of the TypeScript code in this repository.

## The wall

The goal of the clean room here is architectural, not legal: the Go version
must not inherit the TypeScript structure or its accidental behaviour.

- **Dirty side:** the maintainer. Knows the TypeScript tool, writes this brief,
  records fixtures.
- **Clean side:** the implementing agent. Works from this brief, the fixture
  corpus and the public Claude Code documentation only.
- **May cross:** outcomes, acceptance criteria, the public contract (appendix),
  synthetic fixtures and their expected outputs.
- **Must not cross:** source code, pseudocode, internal names, module layout,
  log strings, ADRs of the TypeScript version.
- **Enforced technically, not by instruction.** The Go code lives on an orphan
  branch (`go`, no shared history with `main`). The clean side works in a
  separate single-branch clone of that branch
  (`git clone --single-branch --branch go`), so no TypeScript objects exist
  locally. Its agent settings deny reading the TypeScript checkout and running
  `git fetch` / `git checkout` of other branches; no search or MCP scope covers
  the TypeScript sources. Residual risk: the TypeScript code is one fetch away
  and public on GitHub, so the deny rules carry the wall. Instructions alone
  leak.
- **On a leak**, quarantine the affected artifact and regenerate it in a fresh
  session; do not ask the agent to forget.
- **Evidence:** this dated brief, spec-first commits, a short handoff log.

A Go prototype written with sight of the TypeScript code is not clean. Treat it
as a throwaway spike.

## Principles

When principles conflict, the earlier one wins.

1. **No network.** No outbound connections, no telemetry, no quota polling, no
   price fetching. Opening any port, even on localhost, needs an ADR.
2. **Minimal dependencies.** The Go standard library only (Go ≥ 1.27, which
   ships `encoding/json/v2`). Every third-party module, including test-only
   ones, needs an ADR.
3. **Simplicity.** One binary, no daemon, no config file. Missing input degrades
   to shorter output, never to an error.
4. **Performance.** The statusline is the hot path. It computes nothing it does
   not display and does no work at package init.
5. **Honest numbers.** Never guess a figure. Every cost carries its provenance;
   unknown and estimated values are marked.

## Outcomes

- **O1 Live status.** While working, the user sees at a glance the current
  model and repository, context-window fill, 5-hour and 7-day limit usage with
  reset times, and the session's cost.
- **O2 Pace.** The user can tell whether the current pace will hit a limit
  before it resets.
- **O3 After each task.** A short summary of what the task cost and what drove
  it (model, subagents).
- **O4 Retrospective.** Outside a session: cost and tokens by day, month,
  repository and model, across all sessions, beyond Claude Code's transcript
  retention.
- **O5 Parallel work.** Optionally, how many sessions are running right now.
- **O6 Install.** Installs on macOS and Fedora in under two minutes and
  uninstalls just as cleanly.

## Acceptance criteria

Each criterion has an ID and maps to exactly one acceptance test; CI reports
the IDs. EARS form: _WHEN / WHILE / IF … THE METER SHALL …_

**Statusline (O1, O2)**

- **SL-1** WHEN the statusline runs on a warm cache THE METER SHALL print within
  10 ms at p95, process start included.
- **SL-2** IF stdin is empty, truncated or not JSON THE METER SHALL exit 0 and
  print a shorter line, never a stack trace.
- **SL-3** IF `rate_limits` or any window inside it is absent THE METER SHALL
  omit that window, not show 0 %.
- **SL-4** WHEN `COLUMNS` is set THE METER SHALL keep every line within
  `COLUMNS - 4` characters.
- **SL-5** WHEN `NO_COLOR` is set THE METER SHALL stay fully readable.
- **SL-6** WHEN a limit window is present THE METER SHALL show whether the
  current pace reaches 100 % before `resets_at`.

**Ledger and accounting (O3, O4)**

- **LG-1** WHEN several transcript records share a message id within a session
  THE METER SHALL count that message once, preferring the record with a stop
  reason, otherwise the newest.
- **LG-2** WHEN Claude Code rewrites a transcript (compaction, resume) THE
  METER SHALL keep every request already recorded.
- **LG-3** WHEN a session has subagent transcripts (nested `subagents/`
  folders) THE METER SHALL include them, attributed to the parent session.
- **LG-4** WHEN N processes ingest the same transcripts concurrently THE METER
  SHALL produce exactly the totals of a single process.
- **LG-5** IF a process is killed mid-write THE METER SHALL lose at most the
  record being written and never corrupt earlier ones.
- **LG-6** WHEN transcripts are deleted by Claude Code's retention sweep THE
  METER SHALL still report their sessions.
- **LG-7** WHEN a request comes from a subagent THE METER SHALL attribute it to
  that agent as well as to the parent session.
- **LG-8** WHEN a cost is shown THE METER SHALL show its provenance, and SHALL
  never add `reported` and `estimated` amounts into one figure.

**Live sessions (O5)**

- **LS-1** WHEN sessions are running THE METER SHALL count them from Claude
  Code's running-session registry, and ignore entries whose process is gone.

**Summary and report (O3, O4)**

- **SM-1** WHEN a task ends THE METER SHALL show its summary to the user as a
  `systemMessage` and nothing that makes Claude continue.
- **RP-1** WHEN one year of history is indexed THE METER SHALL produce a report
  in under 1 s.

**Privacy and isolation**

- **PV-1** THE METER SHALL make no network syscalls (verified by a socket
  trace).
- **PV-2** THE METER SHALL store no prompt, response, tool input, email
  address, or account or organisation identifier.

## Domain rules learned from prior art

These are facts about the input, not implementation hints.

- Streaming writes partial assistant records first. First-record-wins
  undercounts output tokens several-fold; counting every row overcounts.
- The transcript format is internal to Claude Code and changes between
  versions. Treat every field as optional; skip and count what does not parse.
- Transcripts are deleted after `cleanupPeriodDays` (default 30). The ledger is
  the only durable record.
- `cost.total_cost_usd` in the statusline payload is a client-side list-price
  estimate and resets on `/clear`.
- `rate_limits` exists only for subscription plans, only after the first
  response, and each window may be missing.
- A slow statusline is cancelled by the next trigger (300 ms debounce); a
  non-zero exit blanks the line.
- On `Stop`, the transcript may not yet contain the final message.

## Data surface

Verified on 2026-12-06 against the docs (Claude Code 2.1.337) and the key
structure of local files (2.1.332). Field names are facts about the input; all
of them are optional at runtime. Docs: [statusline], [hooks], [costs],
[claude-directory].

| Source                          | What it gives                                                                                                                                                                                                                                                                                                                                                                      | Use         |
| ------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------- |
| Statusline stdin                | `model.*`, `workspace.repo.*`, `cost.total_cost_usd` (list price, or org rates under managed `modelPricing`; resets on `/clear`), `context_window.*`, `rate_limits.five_hour/seven_day` (subscribers), `rate_limits.spend_limit` (gateway: `used_usd`, `limit_usd`, `period`), `prompt_cache.*` (main conversation), `effort.level`, `fast_mode`, `session_id`, `transcript_path`  | O1, O2      |
| Transcript assistant records    | `message.id`, `requestId`, `message.model`, `message.stop_reason`, `isSidechain`, `agentId` and `attributionAgent` (subagent files), `message.usage.{input_tokens, output_tokens, cache_read_input_tokens, cache_creation.ephemeral_5m/1h_input_tokens, output_tokens_details.thinking_tokens, server_tool_use.web_search/web_fetch_requests, speed, service_tier, inference_geo}` | O3, O4      |
| `~/.claude/sessions/<pid>.json` | One file per running session (`sessionId`, `pid`, `cwd`, `status`, `startedAt`, `updatedAt`); removed on exit                                                                                                                                                                                                                                                                      | O5          |
| Hooks                           | `Stop` / `SubagentStop` (`agent_transcript_path`), `SessionEnd` (1.5 s budget), `PostToolUse` on the Agent tool (`tool_response.usage`, `modelsUsed`), `Pre/PostModelSwitch` (`pricing`: configured / catalog / default)                                                                                                                                                           | O3 triggers |

Consequences:

- **Context fill.** `used_percentage` counts against the auto-compact window
  (since 2.1.336); the full window is `total_input_tokens / context_window_size`.
  Label which one is shown.
- **Live sessions** come from `~/.claude/sessions/`, not from a home-made
  heartbeat. The docs state its purpose (one file per running session, removed
  on exit, crash leftovers cleared on next launch) but not its schema: read only
  presence, `sessionId` and `pid`, check the process is alive, and hide the
  count if the directory is unreadable.
- **Cost components** an estimate must account for, or flag as not covered:
  - token classes, with 5m and 1h cache writes priced separately;
  - fast mode (`usage.speed`): absolute per-model rates, not a multiplier, so
    the price table has a speed dimension;
  - data residency (`usage.inference_geo`): Claude Code multiplies list price by
    1.1 for residency-billed responses; only `global` has been observed, so any
    other value is flagged, not guessed;
  - server tool requests (`usage.server_tool_use`): counted and shown, but not
    priced, since Claude Code's docs give no rate;
  - `usage.service_tier`: only `standard` observed; any other value is flagged.
- **`~/.claude/stats-cache.json`** is documented as `/usage` totals but absent
  on a current install and has no stated schema. It is not a data source.
- **Org rates.** Under managed `modelPricing` the payload cost uses org rates
  while a list-price estimate does not; the two are never mixed in one figure.
- **No hook carries rate limits**, and the statusline payload reaches no hook.
  The last payload seen is the only local record of limits.
- **Transcripts carry account and organisation IDs** (`session-owner`
  records). They are never stored (PV-2).

[statusline]: https://code.claude.com/docs/en/statusline
[hooks]: https://code.claude.com/docs/en/hooks
[costs]: https://code.claude.com/docs/en/costs
[claude-directory]: https://code.claude.com/docs/en/claude-directory

## Intentional deviations

v1 means the outcomes above, not parity with every behaviour of the TypeScript
tool. Known behaviours that must **not** be reproduced are listed here by the
dirty side, one line each.

- _(to be filled by the maintainer)_

## Non-goals

Web or GUI dashboards, sync between machines, team or organisation analytics,
budgets or alerts, support for other coding agents. New ideas go to a parking
lot (an Ideas Discussion), never into this brief.

## Defaults and open decisions

Defaults below follow from the principles and the research; changing one needs
an ADR. Items marked `[NEEDS CLARIFICATION]` must be settled before the clean
side starts the affected outcome; the clean side stops instead of guessing.

- **Live data:** the statusline payload is the source for O1/O2. No transcript
  parsing on the statusline path beyond an incremental tail.
- **History:** transcripts, ingested incrementally with a per-file checkpoint
  (device, inode, size, mtime, offset of the last complete line); rescan on
  truncation or inode change; whole lines only.
- **Storage:** standard-library append-only segment log under `flock`, one
  write per record, plus snapshots written to a temp file, fsynced and renamed.
  SQLite only via ADR (pure-Go driver; no cgo, no wasm).
- **OpenTelemetry:** out of v1. It has no file exporter and would need a
  long-running receiver.
- **Historical cost:** an embedded price table, versioned with the binary,
  yields `estimated` cost per request at ingest time. Cost components it
  cannot price are flagged, not guessed. The live session shows `reported`
  cost from the payload.
- **Distribution:** a plain binary with `cum install` / `cum uninstall`, which
  edit only the `statusLine` and `hooks` entries of the user's
  `~/.claude/settings.json` (a plugin cannot set `statusLine`). Built from
  source with `go install` or released unsigned; notarisation only via ADR.
  A Claude Code plugin wrapper is a later option, not v1.

## Architecture guardrails

DDD, hexagonal architecture and TDD are means, not ends. A concept goes in only
if it makes a test simpler or separates a dependency. On conflict, principle 3
wins.

### Domain-driven design

Ubiquitous language: these terms mean the same in code, tests, ADRs and the UI.

| Term            | Meaning                                                                                       |
| --------------- | --------------------------------------------------------------------------------------------- |
| **Session**     | One Claude Code session: ID, repository, time span, its subagents.                            |
| **Request**     | One API call: model, tokens, cost. The smallest billable unit, identified by message id.      |
| **Usage**       | Tokens by class (`input`, `output`, `cacheCreation` 5m/1h, `cacheRead`); immutable, additive. |
| **Cost**        | An amount with provenance: `reported` (by Claude Code), `estimated` (price table), `unknown`. |
| **LimitWindow** | A limit window (5h or 7d): percentage used and reset time.                                    |
| **Pace**        | The projection of whether a limit is reached before its reset.                                |
| **Ledger**      | The durable, append-only record of all requests; the single source for reports.               |

- **Value objects** (`Usage`, `Cost`, `Money`, `LimitWindow`) are immutable and
  compared by value. Money is integer micro-dollars in an `int64`, never a
  bare `float`.
- **Aggregate:** `Session` guarantees each request is counted once (LG-1).
- **Bounded contexts:** two only: _Metering_ (capture and record) and
  _Reporting_ (aggregate and present).

### Hexagonal architecture, kept light

- **Core** (`internal/domain`, `internal/app`): pure functions and use cases.
  No `os`, no `time.Now`, no I/O. Time arrives as a parameter or via a `Clock`.
- **Ports** are small interfaces declared where they are consumed:
  `PayloadSource`, `TranscriptSource`, `Ledger`, `PriceBook`, `Clock`.
  Accept interfaces, return structs.
- **Adapters** (`internal/adapter/...`): stdin JSON, transcript files, ledger,
  terminal rendering, price book.
- **Use cases**, one per outcome: `RenderStatus` (O1/O2), `SummarizeTask` (O3),
  `BuildReport` (O4), `CountLiveSessions` (O5).
- **Entry point:** `cmd/cum` wires adapters into use cases with plain
  constructors. No DI framework, no CQRS, no event bus.
- **The boundary is the protection.** Foreign JSON becomes domain types only in
  adapters. Invalid entries are skipped and counted. Panics never reach the
  core.

### Test-driven development, outside in

1. **Walking skeleton first:** Go module, `cmd/cum statusline`, one port, one
   acceptance test green in CI.
2. **Double loop:** each acceptance criterion starts as a failing black-box test
   against the binary; inner red-green-refactor loops until it passes. One
   outcome at a time.
3. **Use-case tests** run against fakes of the ports (in-memory ledger, fixed
   `Clock`), without a mocking library.
4. **Domain tests** are table tests for `Usage` addition, dedup, `Cost`
   provenance, `Pace` and rounding.
5. **Fuzzing** (`go test -fuzz`) for every parser at the boundary: arbitrary
   bytes in, never a panic.
6. **Concurrency test:** spawn N processes ingesting at once; assert exact
   totals (LG-4).
7. **Performance gate:** a startup p95 test on a fixed runner for SL-1, plus
   benchmarks for regressions.
8. **Contract tests:** every adapter of a port passes the same port test suite.
9. **Differential check before release:** the maintainer runs both tools over
   the fixture corpus; each difference is classified as bug, intended deviation
   or cosmetic. The clean side sees only inputs and expected outputs.

Golden files use the standard-library pattern (`testdata/` plus an `-update`
flag). The CLI harness is a small stdlib `exec.Command` runner; `testscript`
only via ADR.

### Package layout (a starting point, not dogma)

```text
cmd/cum/            # main, subcommands, wiring
internal/domain/    # value objects, Session, Pace; pure functions
internal/app/       # use cases and port interfaces
internal/adapter/   # stdin, transcript, ledger, render, pricebook
test/acceptance/    # black-box tests against the binary, named by criterion ID
testdata/           # synthetic fixtures only, never real data
```

## Appendix: public contract

Only what is listed here must stay compatible; everything else may change.
Each entry states why it is retained.

- _(to be filled by the maintainer: subcommands, environment variables,
  output rows, exit codes)_
