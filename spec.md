# Temporal SDK for Perl

## Starting context

Recorded at retrofit migration on 2026-11-12, since the pre-0.7 spec carried no starting-context section.

In the user's words: "You (Claude) are the one building it."

The implementer going into the next cycle is Claude, working session by session; Mason directs the work and is the only one who merges to main.
Each session starts without the prior session's memory, so the ramp comes from the checked-in record: CLAUDE.md for conventions and architecture, the archived specs under `.ai-sessions/`, and `.ai-sessions/lessons.md` for the toolchain gotchas (proto sub-message blessing, one attributed class per file under Future::AsyncAwait on 5.38.2, `Future->call` versus `->wrap`, the post-cancel cluster mechanism).
The codebase is feature-complete and at reference-SDK parity with suites green, so the work ahead is closing tracked follow-ups against a settled surface, not building new subsystems.

## Project overview

A Temporal SDK for Perl.
Temporal is a durable execution platform: workflow code is plain Perl, but its state and progress are persisted by the Temporal server, so it survives process crashes, restarts, and deploys without losing its place.

The SDK drives the Rust `sdk-core` through its C ABI (`temporalio-sdk-core-c-bridge`) via FFI::Platypus.
The async surface is Future::AsyncAwait over IO::Async.
Workflows run in a custom deterministic scheduler (`Temporalio::Workflow::Runner`) that resolves their futures from server activations rather than from wall-clock timers.
Sync activities run in an IO::Async::Function fork pool.

Status is pre-1.0 (the v0.2 line).
The v0.1 and v0.2 feature sets (client, worker, sync/async activities, and workflows with signals, queries, updates, timers, cancellation, continue-as-new, child workflows, external handles, local activities, schedules, Nexus, interceptors, and worker hardening) are implemented and verified live against a dev server.
The R1-R97 remediation and reference-SDK parity cycle completed 2026-07-10, and the issue-closeout plus frontier-review arc (issues #1-#14, #18, and the F1-F15 remediation) merged to main on 2026-11-11 via PR #30.
Suites are green at 859 tests across 197 files including live integration, plus 462 author tests.

Where the SDK direction is contested, the prime directive settles it (archived spec section 0, inherited from v1): Temporal-spec semantics first, Perl idioms second.
Any behavior consistent across two or more reference SDKs is the de facto contract, and `../sdk-python` is the first ground truth.

## Invariants

Rules that hold across every phase: the tech stack and the constraints the project treats as non-negotiable.

- Perl floor is 5.38.0; `feature 'class'` is used everywhere with `no warnings 'experimental::class';` per file.
- The project is three Dist::Zilla distributions in one monorepo: `Alien::Temporalio::Core` (ships the Rust c-bridge from a pinned sdk-rust tag), `Alien::Temporalio::PerlBridge` (builds our Rust shim), and `Temporalio-SDK` (the Perl SDK).
- Protobuf is the pure-Perl `Protobuf` distribution, parser-direct over the vendored proto trees in `sdk/share/proto/`; there is no protoc and no libprotobuf.
- Prime directive: Temporal-spec semantics first, Perl idioms second; when anything conflicts with the spec, the spec wins.
- MUST-match constants (payload encodings, gRPC mappings, retry defaults) are verified against reference-SDK source at implementation time, never from memory; sibling checkouts live at `../sdk-python`, `../sdk-ruby`, `../sdk-rust`, and `../sdk-typescript`, with Python first.
- sdk-core invokes completion callbacks on Tokio threads, which must never touch the Perl interpreter; the Rust shim's trampolines marshal results onto a per-runtime queue and signal an eventfd (a pipe off Linux), drained from the IO::Async loop on the main thread.
- Workflows run in the deterministic `Temporalio::Workflow::Runner`, which resolves `Temporalio::Workflow::Future`s from activation jobs, never via IO::Async timers.
- Sync activities run in an IO::Async::Function fork pool; forked children close inherited file descriptors.
- Dynamic scope across an `await` uses Syntax::Keyword::Dynamically, never `local` (Future::AsyncAwait panics on `local`).
- One attribute-bearing class per file: a class carrying a handler attribute (`:Run`, `:Signal`, `:Query`, `:Update`, `:Init`, `:Defn`) lives one per file (the upstream perl 5.38+/Future::AsyncAwait parser bug tracked as issue #18); a base with no attributes may be shared.
- Subroutine-attribute handlers obey the four constraints in spec section 10.1: `:ATTR(CODE,BEGIN)`, handlers in the base class, the base declared with `class`, and `$data` arrayref-or-undef.
- FFI signatures target the C header at the pinned sdk-rust tag; bumping the pin re-runs the WorkerOptions echo test.
- Every cargo, Alien, or dzil build follows the memory guard: `CARGO_BUILD_JOBS=2` (retry once at 1 on an OOM or signal death), foreground only, generous timeout, never backgrounded.
- A change to the Rust shim runs `cargo test`, regenerates the cbindgen header, and rebuilds the installed `Alien::Temporalio::PerlBridge` so the SDK loads the new symbols.
- Reproduce-first: no fix lands without a RED test that fails for the documented reason; reproduction and fix land in the same commit, so the suite stays green and the repro is permanent coverage.
- Test files use Test2::V1 with the explicit preamble `use v5.38; use warnings; use utf8; use Test2::V1;` (V1 does not auto-enable strict, warnings, or utf8).
- Never commit or merge to main; create a feature branch, commit, push, and open a PR. Only Mason merges to main.

## Available tooling

Tools the `bpe:validator` agent should consult when reviewing diffs in `/bpe:goal` runs. `/bpe:plan` propagates these to per-section declarations in plan.md.

**MCPs:**
- mcp__temporal-docs__search_temporal_knowledge_sources (activation protocol, cancellation types, codec boundaries, update/query semantics, schedule/user-metadata, tracing, replay contracts)

**Skills:**
- temporal:temporal-developer

**Verification command:** `( cd sdk && PERL5LIB=$HOME/perl5/lib/perl5 PATH=$HOME/.local/bin:$PATH prove -lj4 t )`

**Notes:** The validator holds every diff to the section-0 parity bar, verifying MUST-match semantics against the sibling checkouts (`../sdk-python` first), not from memory. Repo gates beyond the verification command: `( cd sdk && PERL5LIB=$HOME/perl5/lib/perl5 prove -lj4 xt )` for author and POD tests; `( cd ext/temporalio-perl-bridge && cargo test )` plus `dzil test` for the Rust shim and the per-distribution checks. Integration files `skip_all` without a dev server, so a green suite offline is expected. Any shim change follows the memory guard and the rebuild protocol stated in Invariants.

## Roadmap / phase log

**Shipped:**
- v1: the original public API, client, worker, sync/async activities, and workflows with signals, queries, wait_condition, cancellation, continue-as-new, and data conversion (`.ai-sessions/v1/`).
- live-hardening: the B0-B13 phase that fixed the 11 field-report bugs from the samples repo (`.ai-sessions/live-hardening/`).
- r1-r97-remediation: 97 requirements carrying the SDK to reference-SDK parity, 77 TDD steps, completed 2026-07-10 (`.ai-sessions/r1-r97-remediation/`).
- issue-closeout: issues #1-#14 and #18 plus the F1-F15 frontier-review remediation, merged to main 2026-11-11 via PR #30 (`.ai-sessions/issue-closeout/`).

**Upcoming:**
- Close the ten open follow-up issues (#21-#29 and #31): the evict-and-free and shutdown-observer bugs (#21, #24, #31), the fetch_history raw-history gap (#23), the validator-mutation and tasks-remain items (#25, #22), the Duration and Timestamp dedup cleanups (#27, #28), the test-fixture signature drift (#26), and the Future::AsyncAwait upstream report (#29).

**Deferred:**
- Legacy build-id client RPCs (`update_worker_build_id_compatibility`, `get_worker_build_id_compatibility`, `get_worker_task_reachability`): deprecated in the reference SDKs, superseded by deployment-based worker versioning, and reachable through the raw service escape hatch, so wrapping them waits on real demand.
- Time-skipping test environment: tests use the replay harness or a real dev server today; a time-skipping `WorkflowEnvironment` is not planned for this cycle.
- CPAN distribution: the three distributions install from git; publishing waits on a 1.0 decision the project is not committing to yet.

## Goals

- Close the ten open follow-up issues (#21-#29 and #31) against the settled v0.2 surface, each a reproduce-first TDD step with one green commit, holding the reference-SDK parity bar.
- Keep the suite green at every commit, including live integration when a dev server is present, and keep POD in step with any public-behavior change.
- Keep the public API pre-1.0; the project is not committing to a 1.0 or a CPAN release in this cycle.

## Non-goals

- Windows native support. The callback bridge uses eventfd on Linux and a pipe elsewhere, and the build targets Linux and other Unix-like platforms; native Windows is not a goal.
- Any behavior beyond the tracked issues. A new defect found while closing an issue is filed as a fresh issue, not folded into the current step.

## Component boundaries

The ten open issues cluster by area, the same way the issue-closeout arc did; land one issue per step, and the sites are independent.

- Runner (`Workflow/Runner.pm`): #21 (free the runner after evicting a run whose handler is parked on a plain Future), #25 (update-validator in-place mutation of a reference-typed argument reaching the handler), #22 (the eviction tasks-remain tripwire).
- Worker lifecycle (`Worker.pm`, `Test/Worker.pm`): #24 (a second late-failure observer on a repeated wedged shutdown), #31 (macOS dev-server shutdown hanging after a fork-pool activity).
- Client and WorkflowHandle (`Client/WorkflowHandle.pm`): #23 (fetch_history returning an empty history when the server sends raw_history).
- Schedule and shared Duration conversion (`Schedule/*`, `Workflow/Runner.pm`): #27 (one Timestamp pair across the Schedule modules), #28 (folding the backoff-timer Duration read into `seconds_from_duration`).
- Test fixtures (`t/`): #26 (`activity_inbound_headers.t` FakePool::invoke no longer matching Pool::invoke's signature).
- Upstream (`t/unit/attribute_handlers.t` plus an external report): #29 (filing the Future::AsyncAwait report for the two-attributed-classes parser death).

## Success criteria

- The ten open follow-up issues are closed, each with a landing commit that carries `Closes #N`.
- `( cd sdk && PERL5LIB=$HOME/perl5/lib/perl5 PATH=$HOME/.local/bin:$PATH prove -lj4 t )` exits 0 at every commit; where a step touches POD, `prove -lj4 xt` exits 0; where a step touches the shim, `cargo test` and the Alien rebuild pass under the memory guard.
- Every fix ships a RED test that failed for the documented reason before the fix and passes after, verified against `../sdk-python` wherever a parity claim is made.
- The public API stays pre-1.0 and the invariants above hold on every change.
