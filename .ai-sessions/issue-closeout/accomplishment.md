# Accomplishment: Issue-Closeout and Frontier Review

**Archived**: 2026-11-12 (at retrofit migration)
**Convergence**: converged (todo.md fully checked; merged to main 2026-11-11 via PR #30)

## Spec Slice

The archived `spec.md` in this directory is the issue-closeout contract: the 15 open GitHub issues (#1-#14 and #18) filed during the R1-R97 remediation cycle and deferred as known follow-ups, plus the F1-F15 frontier-review remediation that followed.
Issue IDs are the GitHub issue numbers (I1-I14, I18) so the spec, its plan, its todo, and the tracker stayed 1:1.
F1-F15 were the four NEEDS FIX and eleven SHIP WITH NITS verdicts from fifteen independent read-only Fable 5.1 reviews, one per issue-closeout commit.
The bar was the prime directive: Temporal-spec semantics first, Python parity (`../sdk-python`) as ground truth, reproduce-first tests, one green commit per step.

## What Got Done

- All 15 issues (I1-I14, I18) landed as reproduce-first TDD steps, one green commit each, in five bands: silent-failure correctness bugs, schedule round-trip data loss, small parity gaps, larger parity features, and cleanup/upstream canary.
- All 15 frontier-review items (F1-F15) landed on top, blocks first, each verified against the code before remediation and shipped as one green commit.
- Reproduce-first discipline held: every defect shipped a RED test that fails for the documented reason and ships as permanent coverage; parity items assert the missing capability against the cited Python source.
- The whole arc merged to main on 2026-11-11 via PR #30 (commit 71b3b91), with CI brought green on Linux (macOS left as allow-failure, tracked as issue #31).

## Deferred or Dropped

Ten follow-ups discovered during the arc were filed as GitHub issues rather than folded in, and are the input to the next cycle:

- #21 Runner not freed after evicting a run whose handler is parked on a plain Future
- #22 Add the eviction tasks-remain tripwire sdk-python has
- #23 fetch_history silently returns an empty history when the server sends raw_history
- #24 Test::Worker shutdown attaches a second late-failure observer on a repeated wedged call
- #25 Update-validator in-place mutation of a reference-typed argument reaches the handler
- #26 activity_inbound_headers.t FakePool::invoke no longer matches Pool::invoke's signature
- #27 Share one Timestamp conversion pair across the Schedule modules
- #28 Fold the Runner's backoff-timer Duration read into seconds_from_duration
- #29 File the Future::AsyncAwait upstream report for the two-attributed-classes parser death
- #31 macOS: dev-server shutdown hangs 30s after a fork-pool activity (tokio SIGCHLD handler replaced by IO::Async)

## Notable Decisions

- Each follow-up was scoped out of its discovering step deliberately so steps stayed atomic; the fixes were filed as issues to keep the arc green and bounded, the same discipline the R1-R97 cycle used.
- F4/F5 corrected two orchestrator errors from the issue-closeout commits: the two-classes canary needed the TODO scoped to the inner assertions so a flip is observable, and the cloud/test/health protos needed re-vendoring byte-identical from the pinned v0.4.0 tag path.
- macOS CI was set to allow-failure rather than blocking the merge, with the fork-pool shutdown hang filed as #31.

## Files Touched

- `spec.md` (this archive; the matching `plan.md` and `todo.md` remain at repo root pending the next `/bpe:plan`, which archives them for the next cycle)
- `sdk/lib/Temporalio/**` (Worker, Runner, Client/WorkflowHandle, Activity/Pool, Schedule/Action, Common/Priority, Contrib/OpenTelemetry, Converter, Core/Proto)
- `ext/temporalio-perl-bridge/src/lib.rs` (I7 fork-pool heartbeat chain)
- `sdk/t/{unit,replay,integration}/**`, `sdk/xt/**` (reproduce-first coverage)
- `.github/workflows/ci.yml`, `README.md`, `CLAUDE.md`

## Lessons Cross-Reference

- `.ai-sessions/lessons.md`: the R8-R10 post-cancel cluster mechanism (parent of #1/#21), the poll-drain parity note (parent of #3/F3), the one-attributed-class-per-file parser death (the #18/F4 canary), and the OTel header round-trip double-wrap (F1).
- Per-step session summaries `.ai-sessions/session-20260913-*` and `.ai-sessions/session-20260914-*` carry the I1-I18 and F1-F15 observation notes; `.ai-sessions/session-20261111-*` carry the CI-green work that preceded the merge.
