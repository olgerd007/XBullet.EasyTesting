# Changelog

Notable changes to XBullet.EasyTesting are documented in this file.

The project follows Semantic Versioning. Package versions are produced from GitHub Release tags.

## [Unreleased]

## [1.3.1] - 2026-12-27

### Fixed

- Update vulnerable transitive dependencies that blocked NuGet restore in CI and CodeQL.
  Keep vulnerability auditing enabled for the full dependency graph.

### Changed

- Refresh stable NuGet dependencies and SHA-pinned GitHub Actions, including both CodeQL steps.

## [1.3.0] - 2026-10-23

### Added

- `TestDurableWorkflow.WithRetries` simulates SDK retry policies and handlers for activities and
  children with manual time, bounded attempts, failure filters, and attempt diagnostics. Fresh
  scopes and inspectable child retry IDs support failure/recovery tests. `TestDurableTaskSequence<TResult>`
  supplies ordered results and failures with explicit exhaustion and reset. See the
  [retry guide](docs/guides/azure-functions-durable-retries.md).
- `TestDurableWorkflow.WithSerialization` optionally snapshots inputs, results, events, and custom
  status with the SDK JSON converter or a caller-supplied `DataConverter`. Typed reads deserialize
  independent values, metadata reuses captured payloads, and converter failures remain observable.
  Direct assignment remains the default. See the
  [workflow guide](docs/guides/azure-functions-durable-workflows.md#enable-serialization-compatibility-checks).
- Added opt-in `SnapshotSettings.NormalizeStringLineEndings()` to compare JSON string values
  across Windows and Linux. Decoded CRLF and CR become LF in actual and existing verified JSON
  without rewriting reviewed files; literal backslash sequences and trailing newlines within
  values are preserved. Reusable and global defaults retain the setting. See
  [snapshot line endings](docs/guides/snapshots/stabilizing-data.md#windows-and-linux-line-endings).
- Durable Entity test helpers record orchestrator calls/signals, provide `client.Entities` metadata
  fixtures and explicit query/cleanup handlers, and execute real SDK entity implementations against
  serialized test-controlled state. Scenario diagnostics/reset include entity client interactions.
  See the [entity guide](docs/guides/azure-functions-durable-entities.md).
- `TestDurableWorkflow` connects client scheduling to named orchestrators, activities, children,
  and external events through host middleware and isolated DI scopes. Result and metadata waits,
  manual context time, scenario diagnostics, and bounded cancellation/drain cleanup support
  application workflow tests. See the [connected workflow guide](docs/guides/azure-functions-durable-workflows.md).
- `TestDurableTaskClient` records orchestration scheduling attempts and supports HTTP starter
  tests using the SDK's status-response helpers. Management handlers cover termination, purge,
  restart, rewind, and history retrieval. Ordered operation recording, fluent assertions, and
  scenario-resource diagnostics/reset support client workflow tests. `TestOrchestrationMetadataBuilder`
  supplies seeded metadata fixtures with typed payloads, status, failure details, and timestamps.
  See the [Durable client guide](docs/guides/azure-functions-durable.md#test-http-starters).
- `TestOrchestrationContext` supports typed input, instance metadata, replay-aware logging, manually
  advanced timers, buffered external events, child orchestration dispatch, and named activity handlers.
  Fluent overrides configure metadata, GUID generation, version comparison, and entity stubs;
  custom status and continuation requests are recorded for assertions. See the
  [Durable context guide](docs/guides/azure-functions-durable.md) and
  [complex orchestration recipes](docs/guides/azure-functions-durable-recipes.md), with the
  [Azure Functions API reference](docs/api/packages/xbullet-easytesting-azurefunctions.md).
- `ShouldMatchSnapshot` extensions support serializable values, inline settings, and named snapshot
  variants. See [snapshot naming](docs/guides/snapshots/files-and-naming.md) and the
  [snapshot core API reference](docs/api/packages/xbullet-easytesting-snapshots-core.md).
- Added executable examples for complete application workflows, Durable orchestration, and
  [end-to-end integration flows](docs/guides/end-to-end-flows.md).

### Fixed

- Recorder-backed responses, including `SnapshotScenario()` results, accept per-assertion HTTP
  exchange options for additional scrubbing, omission, redaction, and format selection. Assertions
  preserve the original recording and cannot restore data excluded or redacted during capture.
- Durable orchestration tests can create and use replay-safe loggers without requiring a running
  Durable runtime.

### Upgrade notes

- See the [Durable context upgrade guidance](docs/guides/azure-functions-durable.md#upgrade-to-130)
  for the new in-memory defaults and explicit control of time, events, and child dispatch.
- See the [snapshot upgrade guidance](docs/guides/snapshots/migration.md#upgrade-to-130) for
  assertion-time exchange configuration and capture-time redaction limits.
- Connected workflow retries, payload serialization, and JSON string line-ending normalization
  are opt-in. Standalone contexts and existing snapshot assertions retain their documented defaults.

## [1.2.1] - 2026-10-20

### Added

- Added `AzureFunctionTestFactory<TEntryPoint>` to reuse a Functions application's `Program.cs`,
  production configuration, and service provider, with final test overrides, function discovery,
  bounded startup waits, and factory-owned async disposal. Hosted services remain stopped;
  in-process middleware is configured explicitly. See the
  [Functions factory guide](docs/guides/azure-functions.md#reuse-programcs-with-a-factory)
  and [Azure Functions API reference](docs/api/packages/xbullet-easytesting-azurefunctions.md).

### Fixed

- Functions test factories reject further use after host service disposal fails, while keeping
  active-scenario disposal rejections retryable and preserving the original cleanup exception.
- Documentation API navigation now opens valid package and namespace pages from the navigation menu.
- Release package validation now runs against the 1.1.0 compatibility baseline when projects
  use the SDK's default packaging setting.

### Security

- Pinned Aspire's transitive MessagePack dependency to 2.5.303 and the container-test SqlClient
  dependency System.Security.Cryptography.Pkcs to 9.0.21 to resolve dependency audit findings.

## [1.1.0] - 2026-10-10

### Added

#### Agent skills for GitHub Copilot, Claude Code, and Codex

Version 1.1.0 introduces three reusable skills for applications that use XBullet.EasyTesting:

- [`easytesting-integration-tests`](agent-kit/skills/easytesting-integration-tests/SKILL.md)
  guides host setup, authenticated endpoint tests, scenario isolation, and response assertions.
- [`easytesting-application-boundaries`](agent-kit/skills/easytesting-application-boundaries/SKILL.md)
  guides persistence, outbound HTTP, messaging, observability, and specialized dependency tests.
- [`easytesting-snapshots`](agent-kit/skills/easytesting-snapshots/SKILL.md)
  guides real HTTP and Newtonsoft.Json contracts, complete exchanges, redaction, and baseline review.

The portable kit includes shared instructions and an installer that preserves existing project
instructions and copies complete skill folders into each agent's native location. It is distributed
with the source, separately from the NuGet packages. Start with the
[agent skills guide](docs/guides/ai-agents.md) for installation and example requests.

### Changed

- Updated `Aspire.Hosting.Testing` to 13.6.0 and `Verify.XunitV3` to 31.28.0.
- Updated the Azure Blob SDK test dependency, `Azure.Storage.Blobs`, to 12.30.0.
- The Azure Blob emulator smoke test explicitly uses service API version `2026-06-06`, matching
  the pinned Azurite 3.37.0 image rather than the SDK's newer default.

## [1.0.19] - 2026-10-05

### Added

- `SnapshotSettings.ScrubbingUrlPathGuids()` stabilizes GUID path segments in JSON `Url` members
  during assertion, including recorder-backed exchanges rendered as JSON, HTTP text, or YAML.
  A predicate overload selects GUID segments by zero-based path position or original value.
  Hosts, query strings, and fragments are preserved. See
  [HTTP redaction and URL stability](docs/guides/snapshots/stabilizing-data.md#http-redaction-and-url-stability).

### Changed

- Exchange snapshot documentation now compares direct and recorder-backed capture, highlights
  the guard against separate recorder options during assertion, and shows where to configure
  capture options and assertion-time scrubbing. See
  [exchange option ownership](docs/guides/snapshots/recipes.md#choose-where-to-configure-exchange-options).

## [1.0.18] - 2026-10-04

### Added

- Azure Functions hosts now support registered scenario resources, serialized scenario scopes,
  shared failure diagnostics, and the `FunctionScenario` and `FunctionScopedTest` bases. Original
  failures and cancellation tokens survive invocation disposal and scenario cleanup errors. See
  [Functions scenarios](docs/guides/azure-functions.md#scenario-resources-and-domain-helpers).
- Messaging assertions now support route counts, predicate selection, absence checks, exact global
  and route sequences, and partial typed payload matching. Collection failures use one consistent
  snapshot and include message positions, routes, types, and payloads. See
  [messaging assertions](docs/guides/messaging.md#counts-filtering-payloads-and-order).
- Added framework-independent `Eventually.AssertAsync` and `Eventually.WaitUntilAsync` for
  background work, with cooperative deadlines, caller cancellation, sequential polling, fake-time
  support, and timeout diagnostics retaining the last assertion failure. See
  [eventual assertions](docs/guides/eventual-assertions.md).
- `EasyTestHost.Create<TEntryPoint>().UseEnvironment(environmentName)` selects the host environment
  before application startup, including for scenario child hosts. The default remains `Testing`.
  See [host environments](docs/concepts/test-hosts.md#choose-the-host-environment).
- `Scenario<TEntryPoint>` provides reusable domain arrangement, guarded configuration, and
  immediate or deferred single-use setup. `ScopedTest<TEntryPoint, TFactory>` provides a concrete
  factory and isolated test runner with cancellation, failure diagnostics, and cleanup. Both bases
  are test-framework-independent. See
  [domain scenarios and scoped tests](docs/concepts/scenarios-and-isolation.md#reusable-domain-scenarios).

### Fixed

- Message diagnostics now derive the count and message list from one snapshot, preventing
  inconsistent counts during concurrent publication or reset. See
  [messaging diagnostics](docs/guides/messaging.md#negative-behavior-and-diagnostics).

## [1.0.17] - 2026-10-01

### Changed

- Structured member and path scrubbers now preserve values already represented by `{Redacted}`,
  including redacted HTTP header arrays, so security redaction remains authoritative. See
  [HTTP redaction and URL stability](docs/guides/snapshots/stabilizing-data.md#http-redaction-and-url-stability).

## [1.0.16] - 2026-09-30

### Added

- Fluent scenarios can attach delegating handlers with `TestScenarioBuilder.WithHandler`, and
  `XBullet.EasyTesting.Snapshots.Http` provides `SnapshotScenario()` to configure pre-transport
  request capture with `HttpExchangeRecorder` automatically. See the
  [complete TestServer exchange recipe](docs/guides/snapshots/recipes.md#complete-testserver-exchanges)
  and [snapshot HTTP API reference](docs/api/packages/xbullet-easytesting-snapshots-http.md).
- Built-in response, controller, exchange, and outbound HTTP snapshot assertions accept inline
  `Action<T>` callbacks for capture options and snapshot settings while retaining their existing
  object-based overloads. See the
  [snapshot recipes](docs/guides/snapshots/recipes.md#complete-testserver-exchanges).
- `TestScenarioBuilder.WithJsonOptions` applies one JSON convention to scenario request helpers,
  while `PostJson` and `PutJson` also accept per-request `JsonSerializerOptions` overrides. This
  allows request payloads to use the application's converters, including string enum serialization.
  See [application JSON conventions](docs/getting-started/first-controller-test.md#match-application-json-conventions)
  and the [core API reference](docs/api/packages/xbullet-easytesting.md).
- Fluent scenarios automatically use the hosted application's MVC JSON options for `PostJson` and
  `PutJson`, falling back to minimal-API HTTP JSON options when MVC is not registered. Scenario and
  per-request options remain explicit overrides.

## [1.0.15] - 2026-09-29

### Added

- Added bounded request, response, and exchange capture controls to `StubHttpMessageHandler`,
  including truncation metadata for recorded requests, responses, and snapshots. See the
  [outbound HTTP guide](docs/guides/outbound-http.md#bound-retained-http-data).

### Changed

- Moved the documentation coverage inventory into the contributor documentation, replaced completed
  public roadmaps with durable redirects, and added generated-redirect validation to documentation
  builds.
- Optimized HTTP stub matching, snapshot comparison and scrubbing, and recorded-message inspection
  on high-volume test paths without changing their default behavior.
- Added repository-wide C# style conventions with build-time enforcement and contributor guidance.

### Fixed

- EF-backed test factories now suppress only EF Core's expected
  `ManyServiceProvidersCreatedWarning`, preventing suites that treat warnings as exceptions from
  failing after creating more than twenty isolated scenario databases.
- HTTP exchange snapshots now omit absent send and response-body failures across direct, recorded,
  and outbound-stub captures while preserving full diagnostics when a failure occurs.

## [1.0.14] - 2026-09-27

### Added

- Added a task-oriented documentation site with getting-started material, package guides,
  cross-cutting concepts, snapshot workflows, troubleshooting guidance, and searchable Docfx API
  reference pages.
- Added executable documentation examples synchronized from the multi-target test suite, plus
  Markdown, snippet, generated-reference, and link validation in local builds and CI.

### Changed

- Expanded public API XML documentation across all packages to describe parameters, generic
  parameters, nullable and default behavior, callbacks, cancellation, return values, ownership,
  units, accepted values, and side effects.
- Added a repository-wide XML documentation verifier for enforcing the documentation review
  requirements.

## [1.0.13] - 2026-09-26

### Added

- Opt-in HTTP transcript (`.verified.txt`) and YAML (`.verified.yaml`) formats for complete
  controller and outbound-stub HTTP exchange snapshots, while JSON remains the default.
- `HttpExchangeSnapshotOptionsDefaults.Global`, `Create(...)`, and `ExtendGlobal(...)` for
  module-wide complete HTTP exchange capture and format conventions.

### Changed

- Optimized concurrent rule matching and header capture in `StubHttpMessageHandler`, reducing
  per-request locking and allocations while preserving registration-order matching.

## [1.0.12] - 2026-09-25

### Added

- `SnapshotSettingsDefaults.ExtendGlobal(Action<SnapshotSettings>)` for adding per-assertion
  configuration to an independent copy of the global snapshot defaults.
- `ControllerSnapshotOptionsDefaults.Global` and `ExtendGlobal(...)` for reusable controller
  capture defaults with independently copied, mergeable local options.

### Changed

- Explicit `SnapshotSettings` now merge with configured global defaults. Collection-based rules
  are combined, and explicitly configured local scalar values take precedence.

### Fixed

- `HttpExchangeRecorder` now preserves `ResponseHeadersRead` and records response bodies as callers
  consume them instead of buffering them inside `SendAsync`. Unread bodies and body-read failures
  are represented separately from send failures.
- JSON HTTP exchange snapshots omit a missing body failure to preserve the established snapshot
  shape.

### Security

- Snapshot request URLs now redact `secret` and `sas` query parameters by default across
  controller, complete HTTP-exchange, and outbound HTTP-stub snapshots.

## [1.0.11] - 2026-09-24

### Added

- Optional project-wide snapshot defaults through `SnapshotSettingsDefaults.Global`, with an
  independent settings copy created for every assertion and explicit per-test settings taking
  precedence.

## [1.0.9] - 2026-09-24

### Added

- Complete outbound HTTP exchange recording, including responses, send failures, partial response
  bodies, and content-read failures.
- Snapshot assertions for one or all recorded outbound HTTP exchanges with structural JSON bodies
  and independent request and response header filtering and redaction.
- Transport-independent exchange recording for real `HttpClient`, TestServer, and
  `WebApplicationFactory` clients through `HttpExchangeRecorder` and `TestClientBuilder.WithHandler`.
- Response-based full-exchange verification with `response.ShouldMatchHttpExchangeSnapshot()` and
  `response.VerifyHttpExchangeSnapshot()`. Recorder captures are associated with returned responses,
  preserving request bodies even when TestServer consumes or replaces request content.
- Per-client and factory-helper recorder setup, allowing tests to verify a response without retaining
  the recorder while keeping recorded state isolated between parallel test scenarios.
- Request snapshot customization for header and query-value redaction, nested request-body member
  and JSON-path scrubbing, and dynamic URL normalization. Authentication, API-key, cookie, tracing,
  and XBullet test-transport headers are excluded by default.

## [1.0.8] - 2026-09-21

### Added

- Opt-in hybrid default authentication for real application credentials and simulated XBullet
  identities on the same default-authorized endpoint.
- In-memory Durable orchestration activity dispatch with recorded activity calls for testing
  orchestrators against real activity implementations.

### Fixed

- Identity principal creation now supports user stores that do not implement role or claim APIs,
  including `AddIdentityApiEndpoints<TUser>()` applications without role services.
- Azure Functions test invocations now resolve functions and middleware from a fresh asynchronous
  dependency-injection scope and dispose that scope after each invocation.

### Security

- HTTP and Azure transport stub diagnostics now redact sensitive query-string values, including
  access tokens, API keys, secrets, authorization codes, and Azure SAS fields.

## [1.0.7] - 2026-09-19

### Added

- Explicit .NET 9 package targeting and CI coverage alongside .NET 8 and .NET 10.
- Opt-in preservation of an application's default authentication scheme, named simulated schemes,
  ASP.NET Core Identity user seeding and principal linkage, and transport of real Identity bearer
  tokens without JWT-specific test configuration.
- Early minimal-host settings for connection strings and other values consumed during top-level
  startup.
- EF Core context-factory replacement, custom scenario database lifecycle hooks, and fluent custom
  recreation callbacks.
- SQLite pool clearing, transient file-lock retries, and terminal cleanup diagnostics.
- Guidance for hybrid simulated-identity and real-handler testing in one test project.

## [1.0.6] - 2026-09-18

### Added

- Configurable snapshot placement with `BesideSourceFile()` and a context-aware directory resolver.
- Plain-text snapshot assertions with `.txt` files and the existing update, diff, catalog, and
  maintenance workflow.
- Runtime-qualified received files for safe parallel multi-targeted test runs, plus deterministic
  filename shortening and hashed parameter variants.
- Default redaction of sensitive query parameters, outbound-request header redaction, and safe
  merging of duplicate response and content headers.
- Snapshot test coverage hardened across public HTTP assertions, structured diagnostics, redaction,
  location, acceptance, and maintenance paths, with enforced CI coverage thresholds.

## [1.0.5] - 2026-09-18

### Added

- Structured raw JSON and HTTP-content snapshot assertions backed by `System.Text.Json`, producing
  `.received.json` and `.verified.json` files.
- Lossless JSON body capture for controller responses and recorded HTTP requests, including large
  and high-precision number tokens and strict structured JSON media-type recognition.
- Atomic, parallel-safe snapshot writes; portable collision-resistant filenames; and named
  snapshot variants for parameterized tests and multiple assertions in one test method.
- Extended JSON Pointer transformations for targeted scrubbing, ignoring, replacement, hashing,
  array sorting, and opt-in canonical object ordering, with strict date handling and scrubber
  output validation.
- Safer HTTP snapshots with header omission and redaction, expanded sensitive-header defaults,
  response-body JSON assertions, and repeatable verification after seekable content is consumed.
- JSONPath mismatch diagnostics with expected and actual values; instance-scoped obsolete snapshot
  tracking and reusable defaults; guarded bulk maintenance; and explicit CI update authorization.
- Split snapshots into lightweight `XBullet.EasyTesting.Snapshots.Core` and outbound-request
  `XBullet.EasyTesting.Snapshots.Http` packages, with the original package retained as a
  type-forwarding compatibility facade.
- A bulk external-catalog synchronization workflow in the sample test API that upserts products
  and persists success or failure audit records, with integration coverage for outbound HTTP,
  database state, validation, and upstream failures.
- A Kafka-triggered order-pricing function sample that calls an external HTTP API, records the
  enriched total, and preserves upstream exceptions for broker retry behavior.

## [1.0.4] - 2026-09-16

### Added

- Startup-based authenticated and EF Core test hosts that run `IntegrationTestStartup`-style
  pipelines on `TestServer` without invoking `Program.Main`, while preserving injected
  configuration and per-scenario database support.
- A Federation authentication profile with an additional API-user identity and replaceable claims
  principal materialization for applications that require concrete identity subclasses.
- A pre-host asynchronous scenario-environment lifecycle for external dependencies, including
  dynamic configuration and service registration, typed resource lookup, failure diagnostics,
  reverse-order cleanup, and fluent or factory-derived registration.
- An initial `XBullet.EasyTesting.Observability` package with bounded structured `ILogger`,
  `Activity`, and metric capture; fluent assertions; scenario failure diagnostics; source and meter
  filtering; and optional deterministic `FakeTimeProvider` registration.
- An initial `XBullet.EasyTesting.Testcontainers` package with generic scenario-owned containers,
  native readiness checks, dynamic endpoint injection, bounded failure diagnostics, and convenient
  PostgreSQL, SQL Server, Kafka, Redis, RabbitMQ, Azurite, and Service Bus emulator registrations,
  backed by explicit real-service smoke tests that can be run on demand.
- An initial `XBullet.EasyTesting.Aspire` package for closed-box distributed tests with AppHost
  customization, resource health waits, endpoint and connection-string access, bounded resource
  logs, state-aware failure diagnostics, and deterministic asynchronous cleanup.
- An initial `XBullet.EasyTesting.Azure` package with concrete Azure SDK responses, response and
  pageable factories, a deterministic recording token credential, direct client replacement, and a
  scripted HTTP pipeline transport with request verification and redacted scenario diagnostics.

### Security

- Enforced NuGet auditing for moderate, high, and critical vulnerabilities.
- Enabled all built-in .NET security analyzers and added CodeQL and dependency-review workflows.
- Pinned every GitHub Action to an immutable commit SHA.

## [1.0.3] - 2026-09-15

### Added

- A first-class EF Core in-memory test factory with automatic per-scenario database isolation.
- Multi-targeted packages and test coverage for .NET 8 and .NET 10.
- Package validation against the latest stable release to detect binary compatibility breaks.
- Public API approval baselines for every package.
- Windows and Ubuntu CI test coverage with Cobertura coverage artifacts.
- Focused NuGet README content for each package.
- Test-framework-agnostic fluent assertions for scenario responses and recorded messages.

## [0.2.0] - 2026-09-15

### Added

- Authenticated ASP.NET Core controller test hosting with fluent user profiles.
- Optional end-to-end JWT, API-key, and client-certificate authentication using locally signed
  tokens, OIDC backchannel validation, JWKS rotation, named authorities, negative token scenarios,
  redacted event assertions and diagnostics, saved access tokens, real credential injection,
  composite identities, and authentication properties.
- Entity Framework Core database scenarios.
- A composable `EasyTestHost` builder and arrange/client/request scenario API.
- Per-test `TestScenarioScope` isolation for databases, mutable test resources,
  service/configuration overrides, and pre-cleanup failure diagnostics.
- Outbound HTTP stubs with query, header, structural JSON body/property/path, and custom request
  predicates, response sequences, delays, timeouts, cancellation and malformed-response faults,
  per-rule mismatch diagnostics, dynamic responses, call verification, and request snapshots.
- Transport-neutral message recording.
- Built-in snapshots and an optional Verify.Xunit adapter.
- Isolated Azure Functions test host with complete function contexts, captured input/output bindings,
  retry construction, middleware execution, multiple-output assertions, and fluent HTTP, timer,
  Kafka, Service Bus, Queue Storage, Blob, Event Grid, and Event Hubs trigger data.
- CI preview packages and guarded stable/pre-release NuGet publishing flows.
