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
- follow-up closeout: close the ten open follow-up issues #21-#29 and #31 against the settled v0.2 surface, one reproduce-first TDD step and one green commit each. The evict-and-free and shutdown-observer bugs are #21, #24, and #31; the fetch_history raw-history gap is #23; the validator-mutation and tasks-remain items are #25 and #22; the Duration and Timestamp dedup cleanups are #27 and #28; the test-fixture signature drift is #26; the Future::AsyncAwait upstream report is #29.

**Deferred:**
- Legacy build-id client RPCs (`update_worker_build_id_compatibility`, `get_worker_build_id_compatibility`, `get_worker_task_reachability`): deprecated in the reference SDKs, superseded by deployment-based worker versioning, and reachable through the raw service escape hatch, so wrapping them waits on real demand.
- Time-skipping test environment: tests use the replay harness or a real dev server today; a time-skipping `WorkflowEnvironment` is not planned for this cycle.
- CPAN distribution: the three distributions install from git; publishing waits on a 1.0 decision the project is not committing to yet.

## Goals

Goals describes the Temporal SDK for Perl as it behaves today, one entry per feature, and is the first place to look for what exists.
A sentence that starts `Planned (ITEM):` is behavior the named Roadmap Upcoming item will build; it is not built yet, and it loses the prefix when the item ships.
A sentence that starts `Known gap:` is a place where the code or the docs fall short of the entry, with the Upcoming item or issue that covers it.
A phase edits the entry of the feature it changes; it never adds a section named for a release or an issue.
Decision records for the behavior below live in the archives under `.ai-sessions/`: `v1/spec.md` for the original contracts, `r1-r97-remediation/` for the parity decisions, and `issue-closeout/` for the follow-up fixes.
Module paths in this section are relative to `sdk/lib/Temporalio/`, and Docs cells name sections of the repository README, which is the project's documentation.

### Feature Status

| Feature | State | Open Work | Docs | Code |
|---------|-------|-----------|------|------|
| Client connection | Unreleased | #32 | README "Client", "Temporal Cloud (mTLS and API keys)" | `Client.pm`, `Client/{Connection,TlsConfig,RetryConfig,KeepAliveConfig,HttpConnectProxyConfig}.pm` |
| Workflow handles | Unreleased | #23 | README "Client", "Running workflows" | `Client/{WorkflowHandle,WorkflowUpdateHandle,WorkflowHistory,HistoryEventIterator,WorkflowExecutionIterator,AsyncActivityHandle}.pm` |
| Raw service clients | Unreleased | none | README "Client" | `Client/{RawService,WorkflowService,OperatorService,CloudService,TestService,HealthService}.pm` |
| Schedules | Unreleased | #27 | README "Schedules" | `Schedule.pm`, `Schedule/*.pm`, `Client/{ScheduleHandle,ScheduleListIterator}.pm` |
| Data conversion | Unreleased | none | README "Data conversion" | `Converter/*.pm`, `Payload.pm`, `Payload/*.pm` |
| Environment configuration | Unreleased | none | README "Temporal Cloud (mTLS and API keys)" | `EnvConfig.pm`, `EnvConfig/*.pm` |
| Workers | Unreleased | none | README "Workers" | `Worker.pm`, `Worker/{WorkflowRegistry,ActivityRegistry,NexusRegistry,PollLoop,WorkflowDispatcher,ActivityDispatcher,ActivityCompletion}.pm` |
| Worker tuning and versioning | Unreleased | none | README "Workers" | `Worker/{Tuner,SlotSupplier/*,SlotSupplierRegistry,PollerBehavior/*,DeploymentOptions,DeploymentVersion}.pm` |
| Workflow definition and handlers | Unreleased | #25, #29 | README "Definition", "Workflow logic constraints" | `Workflow.pm`, `Workflow/{Definition,Attributes,Commands}.pm` |
| Workflow execution and eviction | Unreleased | follow-up closeout, #21, #28 | README "Replay", "Workflow logic constraints" | `Workflow/{Runner,Future,DeterminismGuard,Unsafe}.pm` |
| Activity invocation | Unreleased | none | README "Invoking activities" | `Workflow.pm` (execute_activity, execute_local_activity), `Workflow/Commands.pm` |
| Child and external workflows | Unreleased | none | README "Child workflows" | `Workflow/{ChildWorkflowHandle,ExternalWorkflowHandle}.pm` |
| Timers and conditions | Unreleased | none | README "Timers and conditions", "Workflow futures and concurrency" | `Workflow.pm` (sleep, wait_condition), `Workflow/Future.pm` |
| Continue-as-new | Unreleased | none | README "Continue-as-new" | `Workflow/ContinueAsNew.pm` |
| Deterministic time, randomness, and logging | Unreleased | none | README "Deterministic time, randomness, and logging" | `Workflow.pm`, `Workflow/Logger.pm` |
| Workflow patching | Unreleased | none | README "Versioning (patching)" | `Workflow.pm` (patched, deprecate_patch) |
| Exceptions and failure conversion | Unreleased | none | README "Workflow exceptions" | `Exception.pm`, `Exception/*.pm`, `Converter/Failure.pm` |
| Activity definition and context | Unreleased | none | README "Activities", "Activity context" | `Activity.pm`, `Activity/{Definition,FunctionDefinition,Attributes,Context,CancellationDetails}.pm` |
| Heartbeating and activity cancellation | Unreleased | none | README "Heartbeating and cancellation" | `Activity/Context.pm`, `Cancellation.pm` |
| Sync activity fork pool | Unreleased | #31 | README "Concurrency and the fork pool" | `Activity/{Pool,Invocation,ChildCancellation,ChildShutdownEvent}.pm` |
| Common types | Unreleased | none | README "Common types" | `Common/*.pm` |
| Interceptors | Unreleased | #26 | README "Interceptors" | `Interceptor/*.pm`, `Client/Interceptor.pm`, `Worker/Interceptor.pm`, `Worker/_Root*.pm`, `Client/_RootOutbound.pm` |
| Nexus | Unreleased | none | README "Nexus" | `Nexus.pm`, `Nexus/*.pm`, `Workflow/{NexusClient,NexusOperationHandle}.pm`, `Worker/{NexusDispatcher,NexusRegistry}.pm` |
| Runtime and telemetry | Unreleased | none | README "Telemetry" | `Runtime.pm`, `Runtime/*.pm`, `Contrib/OpenTelemetry/TracingInterceptor.pm` |
| Testing utilities | Unreleased | #24, #31 | README "Testing", "Replay" | `Test/{Client,DevServer,Worker,WorkflowReplay,WorkflowReplay/Result}.pm` |

### Rules Every Feature Follows

- Temporal-spec semantics first, Perl idioms second; behavior consistent across two or more reference SDKs is the contract, with `../sdk-python` the first ground truth.
- Every option-taking surface is closed: an unknown key raises `Temporalio::Exception::Argument` before any RPC or command is issued.
- Durations are seconds, fractional allowed, and epoch times are seconds; proto timestamps and durations inside info hashes stay as proto sub-messages.
- Async methods return `Future`s; outside a workflow they are driven by the IO::Async loop, inside a workflow they are awaited and resolved by the deterministic scheduler.
- Every payload crosses the boundary through the client's data converter, codecs outermost-first on encode; headers are blessed Payloads end to end.
- Every error is a `Temporalio::Exception` subclass with a preserved cause chain.
- Public modules carry POD, and a behavior change updates the POD in the same commit.

### Client connection

- `Temporalio::Client->connect($target, %options)` is async and returns a client bound to one gRPC connection, a namespace, a data converter, and a `Temporalio::Runtime`.
- Options: `runtime` (default `Temporalio::Runtime->default`), `namespace` (default `default`), `identity` (default `<pid>@<hostname>`), `api_key`, `tls` (truthy, a hashref, or a `TlsConfig`), `rpc_metadata` (hashref; keys and values may not contain newlines), `retry` (a `RetryConfig`: initial interval 0.1 s, randomization factor 0.2, multiplier 1.5, max interval 5 s, max elapsed 10 s, 10 retries), `keep_alive` (a `KeepAliveConfig`, on by default at 30 s interval and 15 s timeout; `0` disables), `data_converter` (default `Converter::Data->new`), `interceptors` (default empty), `lazy` (default 0), `http_connect_proxy` (hashref or `HttpConnectProxyConfig`, requires `target_host`), `default_workflow_query_reject_condition`.
- `TlsConfig` fields `ca_cert`, `client_cert`, `client_key`, and `server_name` each take PEM content or a readable path, slurped at construction; `client_cert` and `client_key` must be given together. A bare `tls => 1` means system roots and no mTLS. The target scheme is `https` when TLS is configured and `http` otherwise.
- With `lazy => 1`, connect validates options and returns; the core connection opens on the first RPC and concurrent first RPCs share one in-flight connect. `update_api_key` rotates the key on a live connection for subsequent RPCs.
- Known gap: the README mTLS example passes `client_private_key`, which `TlsConfig->new` rejects; the field is `client_key` (#32).

### Workflow handles

- `start_workflow($workflow, \@args, %opts)` returns a `WorkflowHandle` without waiting; `execute_workflow` starts and awaits the result; `signal_with_start_workflow` takes the same options plus the signal. `$workflow` is a type-name string, a `Workflow::Definition` subclass name, or its `:Run` method ref.
- `start_workflow` requires `id` and `task_queue` and accepts `id_reuse_policy`, `id_conflict_policy`, `cron_schedule`, `request_eager_start`, `execution_timeout`, `run_timeout`, `task_timeout`, `start_delay`, `retry_policy`, `priority`, `search_attributes`, `memo`, `headers`, `completion_callbacks`, `links`, `request_id`, `static_summary`, `static_details`, and `versioning_override`.
- `get_workflow_handle($id, run_id, first_execution_run_id)` builds a handle with no RPC. `list_workflows($query, page_size => 1000)` returns an async iterator; `count_workflows($query)` returns `{ count, groups }` with raw Payload group values.
- Handle methods, all async: `result(follow_runs => 1)` follows continue-as-new chains by default and raises `WorkflowContinuedAsNew` with `follow_runs => 0`; `describe`; `cancel`; `terminate(reason, details)`; `reset(workflow_task_finish_event_id, reason, request_id, reset_reapply_type, reset_reapply_exclude_types)`; `signal($name, \@args, headers)`; `query($name, \@args, headers, reject_condition)`, where an omitted `reject_condition` falls back to the client default; `execute_update` (always wait stage `completed`); `start_update($name, \@args, wait_for_stage => 'accepted', update_id => a fresh UUID, result_type, headers)`, where `admitted` is rejected; `get_update_handle($update_id, run_id, result_type)`; `fetch_history_events` and `fetch_history` with `page_size`, `wait_new_event`, `event_filter_type` (default 1), and `skip_archival`.
- `WorkflowUpdateHandle->result` long-polls `PollWorkflowExecutionUpdate` at the completed stage until an outcome arrives; `result_type` is a decode hint handed to the payload converter.
- `async_activity_handle(task_token => ...)` or `(workflow_id, run_id, activity_id)` returns a handle with `heartbeat`, `complete`, `fail($error, last_heartbeat_details)`, and `report_cancellation`, issuing no RPC until called. `reset_workflow` is also available on the client and returns the new run id.
- `WorkflowHistory` wraps an event list; `from_json` loads a CLI or UI download and `to_json` writes one.
- Known gap: `fetch_history` returns an empty history when the server answers with `raw_history` instead of `history` (#23).

### Raw service clients

- `workflow_service`, `operator_service`, `cloud_service`, `test_service`, and `health_service` on the client return handles whose per-RPC methods are generated from the vendored proto service descriptors.
- A raw call takes a request proto instance and returns the decoded response proto.
- Raw calls are single-shot (no core retry), bypass interceptors, and bypass the data converter. They are the escape hatch for any RPC the high-level client does not wrap, including the deprecated build-id RPCs.

### Schedules

- `create_schedule($id, $schedule, %opts)` is async and returns a `ScheduleHandle`; `get_schedule_handle($id)` builds one with no RPC; `list_schedules($query, page_size)` returns an async iterator. `Temporalio::Schedule` is an umbrella that loads every `Schedule::*` class and exports the constructor shorthands `schedule`, `spec`, `calendar`, `range`, `interval`, `state`, `policy`, `backfill`, `update`, and `start_workflow`.
- A `Schedule::Schedule` holds a required `action` plus optional `spec`, `policy`, and `state`. `Spec` carries `calendars`, `intervals`, `cron_expressions`, `skip`, `start_at` and `end_at` (epoch seconds), `jitter` (seconds), and `time_zone_name`. `Policy` defaults: `overlap => 'skip'`, `catchup_window` 365 days, `pause_on_failure` 0. `State` defaults: `paused` 0, `limited_actions` 0, `remaining_actions` 0, optional `note`.
- The action is `Schedule::Action::StartWorkflow` with `workflow`, `args`, `id`, `task_queue`, `execution_timeout`, `run_timeout`, `task_timeout`, `retry_policy`, `memo`, `search_attributes`, `headers`, `priority`, `static_summary`, and `static_details`. Summary and details become the started workflow's fixed UI metadata and accept a string or a pre-encoded Payload.
- Handle methods, all async: `describe`, `update($updater)`, `delete`, `pause(note)`, `unpause(note)`, `trigger(overlap)`, and `backfill(@backfills)`, where a `Backfill` has an exclusive `start_at`, an inclusive `end_at`, and an optional `overlap`.
- Decode carries every field encode writes, including search attributes without recognized type metadata, which are kept as an untyped residual and re-sent on update.

### Data conversion

- Every payload crossing the boundary (arguments, results, signal, query and update payloads, memos, headers, failures) passes through the client's `Converter::Data`, built from a `payload_converter` (default the five-encoding composite), a `failure_converter` (default `Converter::Failure->new`), and `payload_codecs` (default empty).
- The default payload composite tries encodings in Temporal-spec order: `binary/null` for undef, `binary/plain` for `Payload::RawBytes`, `json/protobuf` and `binary/protobuf` for proto messages (`Payload::BinaryProto` forces bytes), and `json/plain` for everything else. The first converter that returns a payload wins; `from_payload` takes an optional type hint.
- Codecs implement async `encode` and `decode` over arrays of payloads. They run outermost-first on encode and in reverse on decode, including the payloads nested inside failure protos.
- `Converter::Failure` has one option, `encode_common_attributes` (default 0); when set, message and stack trace move into an encoded-attributes payload the codec chain can encrypt, and decode restores unconditionally. A plain string death converts as an Application failure of type `Temporalio::Exception::Plain`; a foreign object as its class name. The failure category is `application` or `benign`.

### Environment configuration

- `Temporalio::EnvConfig::ClientConfig->load(config_file_strict)` reads every profile from the TOML config file (path from `TEMPORAL_CONFIG_FILE` or the platform default) with no environment overrides. `load_client_connect_config(profile, config_file, config_source, disable_env, disable_file, config_file_strict)` loads one profile with environment overrides applied and returns the keyword list `Temporalio::Client->connect` takes.
- A `ClientConfigProfile` has `address`, `namespace`, `api_key`, `tls` (a `ClientConfigTLS` with `disabled`, `server_name`, `server_root_ca_cert`, `client_cert`, `client_private_key`, and `disable_host_verification`, each cert a path or inline data), and `grpc_meta`. `to_connect_config` maps it to connect keywords and `to_tls_config` to a `TlsConfig`.
- `config_source` holding inline TOML is parsed as content; otherwise it is a file path. `config_file` is an alias for `config_source` that is ignored when `disable_file` is set. Loading is done by sdk-core, so profile and override semantics match the reference SDKs.

### Workers

- `Temporalio::Worker->new(%options)` hosts workflow, activity, and Nexus execution for one task queue. `run` is async and stays pending until `shutdown` is called, then drains in-flight tasks and frees the sdk-core worker; `validate` checks the registration against the server without polling; `is_shutdown` reports state.
- Required: `client` and `task_queue`. Registration: `workflows`, `activities`, `nexus_services` (class names), and `interceptors`, each defaulting to an empty list.
- Concurrency and caching defaults: `max_cached_workflows` 1000, `max_concurrent_workflow_tasks` 100, `max_concurrent_activities` 100, `max_concurrent_local_activities` 100, `max_concurrent_nexus_tasks` 100, `sync_activity_workers` 4 (the fork-pool size), `nonsticky_to_sticky_poll_ratio` 0.2, `sticky_queue_schedule_to_start_timeout` 10 s; `max_activities_per_second` and `max_task_queue_activities_per_second` are unset.
- Heartbeat throttling: `default_heartbeat_throttle_interval` 30 s and `max_heartbeat_throttle_interval` 60 s.
- Shutdown and failure: `graceful_shutdown_period` 0 s before activities are hard-cancelled; `on_fatal_error` is called with the error before shutdown begins, cannot stop it, and an exception it raises is warned and dropped while the original failure still propagates from `run`. A dead poll loop keeps draining its queue with failed completions until core finishes shutdown, so cached runs and in-flight activities never wedge the finalize.
- Failure classification: `workflow_failure_exception_types` (default empty) lists exception classes that fail the execution rather than the task; `nondeterminism_as_workflow_fail` (default 0) does the same for `Nondeterminism`.
- Switches: `no_remote_activities`, `disable_eager_activity_execution`, and `disable_determinism_guard`, all default 0; `identity_override` replaces the client identity for this worker.
- One worker runs the activity, workflow, and (when services are registered) Nexus poll loops concurrently on the event loop; workflow runs are cached per run id and evicted on the server's instruction.

### Worker tuning and versioning

- Pollers: `workflow_task_poller_behavior`, `activity_task_poller_behavior`, and `nexus_task_poller_behavior` each take a `PollerBehavior::SimpleMaximum` (`maximum` 5) or a `PollerBehavior::Autoscaling` (`minimum` 1, `maximum` 100, `initial` 5). The older `max_concurrent_workflow_task_polls` and `max_concurrent_activity_task_polls` are accepted as simple maximums and cannot be combined with a behavior for the same kind.
- Slots: `tuner` takes a `Worker::Tuner` holding one slot supplier per kind (workflow, activity, local activity, Nexus). `Tuner->create_fixed(%slots)` builds `SlotSupplier::FixedSize` suppliers; `create_resource_based(%args)` builds `SlotSupplier::ResourceBased` ones with `target_memory_usage`, `target_cpu_usage`, `minimum_slots` 1, `maximum_slots` 500, and `ramp_throttle_ms` 0; `SlotSupplier::Custom` wraps a Perl object implementing the reserve, try-reserve, mark-used, and release callbacks. A `tuner` cannot be combined with the `max_concurrent_*` caps it replaces.
- Versioning: `deployment_options` takes a `Worker::DeploymentOptions` with `version` (a `DeploymentVersion` of `deployment_name` and `build_id`, with a canonical `name.build` string form), `use_worker_versioning` 0, and `default_versioning_behavior` `unspecified`. The legacy `build_id` and `use_worker_versioning` worker options remain for the build-id path.
- A `:VersioningBehavior` attribute on a workflow class pins that type's behavior and overrides the worker default.

### Workflow definition and handlers

- A workflow is a class extending `Workflow::Definition`. Method attributes: `:Run` (one per class; the type name defaults to the class basename when the method is `run`, otherwise the method name, or `:Run('Name')` / `:Run(name=Name)`), `:Signal`, `:Query`, `:Update`, `:UpdateValidator('update-name')`, `:Init` (runs in workflow context before `:Run`, one per class), and `:VersioningBehavior('pinned'|'auto_upgrade'|'unspecified')`, one per class.
- Handler names default to the method name. `dynamic=1` registers the per-kind catch-all, called with `($name, @args)`; a dynamic handler may not carry a name. `:Signal` and `:Update` accept `unfinished_policy=WARN_AND_ABANDON` (default) or `ABANDON`; `:Query` does not. A handler name may not contain `,` or `=`; an unknown option or a duplicate name within a kind raises `Argument` at compile time.
- Runtime handlers: `set_signal_handler`, `set_query_handler`, `set_update_handler(name, code, validator)`, and the `set_dynamic_*` forms install, replace, or (with undef) remove a handler, overriding an attribute handler of the same name; the `get_*` forms read them back. Installing a signal handler drains buffered past signals for that name in arrival order.
- Queries are read-only: a query that mutates state or issues a command fails with `ReadOnly`. An update validator runs synchronously under the same read-only guard before the update is accepted, including the dynamic validator, and a validator returning a pending Future is rejected.
- `all_handlers_finished` reports whether every signal and update handler has completed; at workflow completion, unfinished handlers with the WARN_AND_ABANDON policy produce one warning naming them.
- Two attribute-bearing classes in one compilation unit fail to compile once Future::AsyncAwait is loaded; each workflow and activity class lives in its own file, and a shared base declares no attributed methods.
- Known gap: the update validator receives the decoded arguments by reference, so in-place mutation of a reference-typed argument reaches the handler (#25).
- Known gap: the two-classes parser death is an upstream perl 5.38+ and Future::AsyncAwait bug kept under a canary test, and the upstream report is not yet filed (#29).

### Workflow execution and eviction

- The worker runs each workflow in `Workflow::Runner`, a deterministic scheduler that resolves `Workflow::Future`s from activation jobs and never from the event loop. Workflow code only awaits futures the `Temporalio::Workflow` API created.
- A die escaping the `:Run` body or a handler is classified once, in order: evicting, continue-as-new, cancel requested, `Nondeterminism`, workflow failure, task failure. A `Temporalio::Exception::*` or a class in the worker's `workflow_failure_exception_types` fails the execution; any other die fails the task, which retries. During eviction, settlement emits nothing.
- Runs are cached up to `max_cached_workflows` and evicted on the server's instruction; eviction cancels parked handlers and conditions in one sweep and sends the eviction completion.
- `Nondeterminism` surfaces when replayed commands diverge from history, and becomes an execution failure only when the worker sets `nondeterminism_as_workflow_fail`.
- The determinism guard, installed when `Workflow::Definition` loads and armed at worker construction, traps `time`, `localtime`, `gmtime`, `rand`, `srand`, `sleep`, and the `Time::HiRes` equivalents inside workflow code; IO and process builtins are not trapped, nor are `CORE::`-qualified calls or call sites compiled before the base loaded. `disable_determinism_guard` on the worker turns it off. `Workflow::Unsafe::illegal_call_tracing_disabled` and `durable_scheduler_disabled` run a block with the guard or the scheduler check lifted.
- Known gap: evicting a run whose handler is parked on a plain Future leaves the runner referenced (#21).
  Planned (follow-up closeout): eviction raises a tripwire when tasks remain after the sweep, matching sdk-python. Today the leftover tasks are dropped silently.

### Activity invocation

- `execute_activity($type, %opts)` awaits the result and `start_activity` returns a future. `execute_local_activity` and `start_local_activity` run the activity in-process on the worker.
- Options for remote activities: `args` (default empty), `task_queue`, `activity_id`, the four timeouts `schedule_to_close_timeout`, `schedule_to_start_timeout`, `start_to_close_timeout`, and `heartbeat_timeout` (seconds; at least one of schedule-to-close or start-to-close is required), `retry_policy`, `cancellation_type`, `priority`, `summary`, and `headers`. Local activities drop `task_queue`, `heartbeat_timeout`, and `priority` and add `local_retry_threshold`.
- `cancellation_type` is `try_cancel` (default; the cancel command is emitted and the await fails with `Cancelled` at once), `wait_cancellation_completed` (the await parks until the activity confirms), or `abandon` (no cancel command). A request-cancel command is emitted at most once per activity.
- An activity failure arrives as `Exception::Activity` wrapping the activity's own error as `cause`; an unknown option key raises `Argument` before any command is emitted.

### Child and external workflows

- `start_child_workflow($workflow, %opts)` awaits the child's start and returns a `ChildWorkflowHandle`; `execute_child_workflow` also awaits the result. `$workflow` resolves the same way as on the client.
- Options: `args`, `id` (default derived from the deterministic RNG), `task_queue` (default the parent's), `parent_close_policy` (`terminate` default, `abandon`, `request_cancel`), `cancellation_type` (`abandon`, `try_cancel`, `wait_cancellation_completed`, `wait_cancellation_requested`), `id_reuse_policy` (`allow_duplicate`, `allow_duplicate_failed_only`, `reject_duplicate`, `terminate_if_running`), `execution_timeout`, `run_timeout`, `task_timeout`, `retry_policy`, `memo`, `search_attributes`, and `headers`.
- The handle exposes `id`, `first_execution_run_id`, `result`, `signal($name, args, headers)`, and `cancel`; a child failure raises `Exception::ChildWorkflow` at the await.
- `get_external_workflow_handle($workflow_id, run_id)` returns a handle whose `signal` and `cancel` go through the command stream, never a client RPC.

### Timers and conditions

- `sleep($seconds, summary)` and `start_timer($seconds, summary)` create durable timers; `sleep` is awaited and `start_timer` returns the future. A `summary` is carried on the timer command's user metadata.
- `wait_condition($predicate, timeout, timeout_summary)` resolves true when the predicate holds, re-checked after every activation, and false when the timeout timer fires first.
- Futures combine with the standard `Future` combinators; `Workflow::Future` marks the futures the scheduler owns, and awaiting any other future inside a workflow is a determinism violation.

### Continue-as-new

- `continue_as_new($workflow, %opts)` throws a control-flow object that ends the run and starts a fresh execution; `$workflow` defaults to the current type. Options: `args`, `task_queue`, `run_timeout`, `task_timeout`, `retry_policy`, `memo`, `search_attributes`, and `headers`.
- Gauges updated each activation: `get_current_history_length` (events), `get_current_history_size` (bytes), and `is_continue_as_new_suggested`. On the client, `result(follow_runs => 1)` follows the chain, and `WorkflowContinuedAsNew` carries `new_run_id` when it does not.

### Deterministic time, randomness, and logging

- `now` and `time` return the activation time; `random` is a replay-stable seeded PRNG; `uuid4` is a replay-stable v4 UUID string; `is_replaying` reports replay.
- `info` returns a fresh hashref per call with `workflow_id`, `run_id`, `workflow_type`, `namespace`, `task_queue`, `attempt`, `patches` (sorted), `search_attributes`, and `memo`. `memo` and `search_attributes` read the current views including `upsert_memo` and `upsert_search_attributes` changes; `get_current_build_id` reads the build id.
- `has_last_completion_result`, `get_last_completion_result`, and `get_last_failure` expose the previous run's outcome for cron and scheduled runs; `has_` distinguishes no result from an undef result.
- `logger` mirrors the Log::Any level API (`trace` through `emergency` plus the `*f` variants) and forwards only while not replaying; the `is_*` predicates always return true. `metric_meter` returns a meter tagged with namespace, task queue, and workflow type that drops values recorded during replay.

### Workflow patching

- `patched($id)` returns true for new executions and for histories that recorded the patch, recording a marker on first use; `deprecate_patch($id)` retires the marker once old executions have drained. Patch ids notified by the server appear in `info->{patches}`.

### Exceptions and failure conversion

- Every SDK error is a `Temporalio::Exception` with `message`, `stack_trace`, and `cause`. Workflow outcomes: `WorkflowFailure` wraps the cause; `Application` carries `type`, `non_retryable`, `details`, `next_retry_delay`, and `category` (`application` or `benign`); `Activity` carries `activity_id`, `activity_type`, `attempt`, `identity`, `retry_state`, and the event ids; `ChildWorkflow` carries namespace, ids, type, `retry_state`, and the event ids; `Cancelled` carries `details`; `Terminated` carries `reason`; `Timeout` carries `timeout_type` and `last_heartbeat_details`; `WorkflowContinuedAsNew` carries `new_run_id`; `WorkflowUpdateFailed` wraps a rejected or failed update; `Nondeterminism`, `ReadOnly`, and `QueryRejected` (`status`) mark the determinism and handler guards.
- Client errors: `RpcError` with `status_code`, `status_name`, and `details`, plus the subclasses `RpcTimeout`, `RpcUnauthenticated`, `RpcPermissionDenied`, and `RpcResourceExhausted`; `NotFound` with `WorkflowNotFound`, `ActivityNotFound`, and `NamespaceNotFound`; `WorkflowAlreadyStarted`; `ScheduleAlreadyRunning`; `Argument` for option errors before any RPC; `DataConverter`, `Bridge`, `Runtime`, `Heartbeat`, `Server`, `ResetWorkflow`, `NexusHandler` (`type`, `retry_behavior`), and `NexusOperation` (endpoint, service, operation, token).
- Failures round-trip through the failure converter preserving the cause chain. A plain die in a workflow body fails the task; a die in an activity converts to an Application failure of type `Temporalio::Exception::Plain`.

### Activity definition and context

- An activity is a method carrying `:Defn` on a class extending `Activity::Definition`. `:Defn('Name')` or `:Defn(name=Name)` sets the type name; the default is the method name, or the class basename when the method is `run`. Options: `sync=1` forces fork-pool execution and `no_thread_cancellation=1` suppresses the cancellation token for that activity; an unknown option raises `Argument` at compile time.
- One class may host any number of `:Defn` methods; two attribute-bearing classes in one file fail to compile under Future::AsyncAwait.
- `Temporalio::Activity` exports the running context: `context()`, `info()`, `heartbeat(@details)`, `cancellation_details()`, `is_worker_shutdown()`, `wait_for_worker_shutdown()`, and `complete_async()`.
- `info` is a hashref with `activity_id`, `activity_type`, `attempt`, `task_queue`, `task_token`, `namespace`, `workflow_id`, `workflow_run_id`, `workflow_type`, `is_local`, `heartbeat_details`, `scheduled_time`, `current_attempt_scheduled_time`, `started_time`, the three timeouts, `priority`, and `retry_policy`; timestamps, durations, priority, and retry policy stay as their proto sub-messages.
- The context also exposes `client`, `data_converter`, `payload_converter`, a `metric_meter` tagged with namespace, task queue, and activity type, and `log_details`, a hashref of the eight contextual fields for structured logging. The SDK mandates no logging framework.
- `complete_async()` throws a sentinel the dispatcher reports as will-complete-async; the activity is then finished through an `AsyncActivityHandle`. Catching the sentinel defeats it.

### Heartbeating and activity cancellation

- `heartbeat(@details)` records liveness and checkpoint details; the worker throttles sends per the heartbeat throttle intervals, and the last details reach the next attempt in `info->{heartbeat_details}`.
- Cancellation arrives through `context->cancellation`, a `Temporalio::Cancellation` with `is_cancelled`, `cancel`, and an awaitable `cancelled` future. Causes: workflow cancel, timeout, pause, reset, not-found, and worker shutdown.
- Once cancelled, `cancellation_details` returns a `CancellationDetails` with `reason` and the boolean causes `not_found`, `cancel_requested`, `paused`, `reset`, `timed_out`, and `worker_shutdown`; it is undef before any cancellation. Worker shutdown is also observable on its own through `is_worker_shutdown` and `wait_for_worker_shutdown`.
- Throwing `Exception::Cancelled` from the body reports the cancelled outcome. Throwing `Exception::Application` with `next_retry_delay` (seconds, fractional allowed) overrides the retry interval for the next attempt within the policy's limits.

### Sync activity fork pool

- A `:Defn` method declared `async` runs on the worker's event loop; a plain method runs in an `IO::Async::Function` fork pool sized by `sync_activity_workers` (default 4) so blocking code never stalls the loop.
- Forked children close inherited file descriptors, relay heartbeats and heartbeat details to the parent over a per-child control channel, and receive cancellation and shutdown frames by task token, so a late frame for a finished token never reaches a later invocation on the same child.
- Heartbeat details are sent only after the payload encodes; a failed encode sends nothing. The interceptor chain and `cancellation_details` are available inside the child exactly as in an async activity.
- Known gap: on macOS the dev server's shutdown hangs about 30 s after a fork-pool activity, because IO::Async's SIGCHLD handler replaces the one tokio installed (#31).

### Common types

- `RetryPolicy`: `initial_interval` 1 s, `backoff_coefficient` 2.0, `maximum_interval` unset, `maximum_attempts` 0 (unlimited), and `non_retryable_error_types`. Accepted by workflow starts, activity options, child workflows, continue-as-new, and schedule actions.
- `Priority`: `priority_key` (int32, lower is higher priority), `fairness_key`, and `fairness_weight`. The guard rejects references, non-integers, and values outside int32 at construction.
- `SearchAttributeKey` constructors `text`, `keyword`, `int`, `double`, `bool`, `datetime`, and `keyword_list`; `TypedSearchAttributes` wraps `[ [$key => $value], ... ]` pairs; `SearchAttributeUpdate` carries a key with a value or an unset flag for `upsert_search_attributes`.
- `VersioningOverride->pinned($deployment_version)` and `->auto_upgrade` for `start_workflow`.
- `Options::assert_known_keys` is the shared strictness check every option-taking surface uses.

### Interceptors

- Client: a class extending `Client::Interceptor` returns an `OutboundInterceptor` from `intercept_client($next)` with `start_workflow`, `signal_with_start_workflow`, `signal_workflow`, `query_workflow`, and `start_workflow_update`, each taking one input and returning a Future, delegating to `next` by default.
- Worker: a class extending `Worker::Interceptor` overrides `intercept_activity`, `intercept_workflow`, and `intercept_nexus_operation`. Inbound: `ActivityInbound` (`init`, `execute_activity`), `WorkflowInbound` (`init`, `execute_workflow`, `handle_signal`, `handle_query`, `validate_update`, `handle_update`), and `NexusOperationInbound` (`execute_nexus_operation_start`, `execute_nexus_operation_cancel`). Outbound, installed by wrapping the object `init` receives: `ActivityOutbound` (`info`, `heartbeat`) and `WorkflowOutbound` (`execute_activity`, `execute_local_activity`, `start_child_workflow`, `signal_child_workflow`, `signal_external_workflow`, `continue_as_new`, `start_nexus_operation`, `info`).
- Chains fold first-listed outermost; a worker inherits the client's list and appends its own. Each input carries a writable `headers` map (`Str => Payload`) that crosses the client and worker boundary and a writable `args`; other fields are read-only.
- Known gap: the `activity_inbound_headers.t` fixture's `FakePool::invoke` no longer matches `Pool::invoke`'s signature (#26).

### Nexus

- A service is a class extending `Nexus::Definition`: `:NexusService('name')` names it, `:SyncOperation('name')` returns the result directly, and `:WorkflowRunOperation('name')` is backed by a workflow the handler starts through `$ctx->start_workflow`, which threads the caller's completion callback onto the start and returns a `Nexus::WorkflowHandle` whose token identifies the operation. Register with `nexus_services` on a worker; the endpoint is provisioned out of band.
- Handler context: `Temporalio::Nexus::context`, `info` (service, operation, endpoint, task queue, namespace), `client`, `logger`, `metric_meter`, `headers`, `in_operation`, `is_worker_shutdown`, and `wait_for_worker_shutdown`. The start context adds `callback`, `callback_header`, `request_id`, and `links`; the cancel context adds `operation_token`.
- Caller side: `create_nexus_client(endpoint, service)` binds a client; `execute_operation($name, $input, %opts)` runs to completion and `start_operation` returns a `NexusOperationHandle` with `result`, `cancel`, and `operation_token`. Options: `schedule_to_close_timeout`, `summary`, `headers` (a plain string map sent as the Nexus header), and `cancellation_type` (`wait_cancellation_completed` default, `abandon`, `try_cancel`, `wait_cancellation_requested`). An operation takes one input value, not an args list. Failure raises `Exception::NexusOperation`.

### Runtime and telemetry

- `Temporalio::Runtime->new(loop, telemetry, worker_heartbeat_interval => 60)` binds sdk-core to an IO::Async loop; `Runtime->default` and `set_default` manage the process default, and `shutdown` frees core resources.
- `TelemetryConfig`: `logging` (default a `LoggingConfig` with a `LoggingFilter` of core `WARN` and other `ERROR`, plus an optional `forward_to` `LogForwardingConfig` wrapping a logger with its four formatting switches on by default), `metrics` (a `PrometheusConfig` with `bind_address` and suffix switches, or an `OpenTelemetryConfig` with `url`, `headers`, `metric_periodicity`, `metric_temporality` `cumulative`, and `protocol` `grpc`), `global_tags`, `attach_service_name` 1, and `metric_prefix`.
- `Runtime->metric_meter` and the workflow, activity, and Nexus context meters create counters, histograms, and gauges with `unit` and `description`; `with_additional_attributes` derives a tagged meter, and the workflow meter suppresses replay. A custom meter backend implements `create_metric`, `record_integer`, `record_float`, `record_duration`, and `new_attributes`, and must never unwind across the C ABI.
- `Contrib::OpenTelemetry::TracingInterceptor->new(tracer, header_key => '_tracer-data', propagator, always_create_workflow_spans => 0)` fills the client, activity-inbound, workflow-inbound, and workflow-outbound roles at once, creating spans for client calls, workflow tasks and handlers (replay-safe, stamped at workflow time), activity execution, and workflow-outbound operations, propagating context through the header. Pass one instance to both connect and the worker.

### Testing utilities

- `Test::DevServer->start(%options)` boots an ephemeral dev server through the `temporal` CLI (an `existing_path` or `TEMPORAL_CLI`, else downloaded by sdk-core) with `port` 0 (core picks and reports the bound endpoint), `namespace` default, `ip` 127.0.0.1, `ui` off, `log_level` warn, `start_timeout` 60, `shutdown_timeout` 30, and `extra_args`; it exposes `target` and `shutdown`.
- `Test::Worker->new(worker, loop)` runs a worker in-process with `await_result($future, timeout 120)`, `await_idempotent`, `await_with_retry`, `start_workflow_with_retry`, and `shutdown(timeout 120)`, which raises when the drain wedges instead of reporting success. `Test::Client::connect_with_retry` retries a connect until the server answers.
- `Test::WorkflowReplay->new(workflow_class, payload_converter, workflow_failure_exception_types, nondeterminism_as_workflow_fail, namespace, task_queue, interceptors, metric_meter)` drives the deterministic runner: `push_activation` returns emitted commands; `replay_history` pushes a real History through core's replayer and raises `Nondeterminism` on divergence; `replay_workflow` and `replay_workflows($histories, raise_on_replay_failure)` take `WorkflowHistory` objects and return per-history results.
- Known gap: `Test::Worker->shutdown` attaches a second late-failure observer when called again after a wedge (#24).
- Known gap: on macOS the dev server shutdown hangs about 30 s after a fork-pool activity (#31).

## Non-goals

- Windows native support. The callback bridge uses eventfd on Linux and a pipe elsewhere, and the build targets Linux and other Unix-like platforms; native Windows is not a goal.
- Any behavior beyond the tracked issues. A new defect found while closing an issue is filed as a fresh issue, not folded into the current step.

## Component boundaries

Three distributions in one monorepo, layered, with the Perl SDK split into components that own one surface each.

- `alien-core/` (`Alien::Temporalio::Core`) builds and ships `libtemporalio_sdk_core_c_bridge` from a pinned sdk-rust tag; FFI signatures target the C header at that tag.
- `ext/temporalio-perl-bridge/` is the Rust shim, built by `alien-perl-bridge/`. It owns every crossing from a Tokio thread back to Perl: completion trampolines push results onto a per-runtime queue and signal an eventfd (a pipe off Linux), and the log-forwarding, metric-meter, and slot-supplier callbacks go through the same queue. Nothing on a Tokio thread touches the interpreter.
- `Core/` (FFI, Proto, Callback, ByteArray) binds the C header and the vendored protos; `Runtime/` owns the core runtime, telemetry configuration, and the metric meter.
- `Client/` owns the connection, the raw service handles, and the workflow, update, schedule, and async-activity handles; `Converter/` and `Payload/` own every byte that crosses the wire; `EnvConfig/` owns profile loading.
- `Worker/` owns registration, the poll loops, the dispatchers, tuning, and versioning; `Workflow/` owns the deterministic runner, definitions, commands, and futures and never touches the event loop's timers; `Activity/` owns definitions, the context, and the fork pool, whose children close inherited descriptors and talk to the parent only over the control channel.
- `Schedule/`, `Nexus/`, `Interceptor/`, `Common/`, and `Exception/` are value and policy layers shared across the surfaces above; `Contrib/` holds the shipped OpenTelemetry interceptor; `Test/` holds the in-process worker, dev server, and replay harness.
- `sdk/share/proto/` holds the vendored proto trees, byte-identical to the pinned tag, parsed at runtime by the pure-Perl `Protobuf` distribution.

## Success criteria

- `( cd sdk && PERL5LIB=$HOME/perl5/lib/perl5 PATH=$HOME/.local/bin:$PATH prove -lj4 t )` exits 0 at every commit, with the integration files passing against a dev server when one is present and skipping cleanly when it is not; `( cd sdk && PERL5LIB=$HOME/perl5/lib/perl5 prove -lj4 xt )` exits 0 so every public module's POD is complete; `cargo test` and the Alien rebuild pass under the memory guard whenever the shim changes.
- Every fix ships a RED test that failed for the documented reason before the fix and passes after, and every parity claim is verified against `../sdk-python` at implementation time.
- The replay suite under `sdk/t/replay/` catches a nondeterministic change to any workflow-facing feature in Goals without a server.
- Every row of the Feature Status table reads Unreleased until the project's own release checklist flips it; the public API stays pre-1.0 and the invariants above hold on every change.
