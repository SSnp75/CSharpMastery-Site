# Projects

Ten projects prove that you can apply C# beyond exercises. Each project section below lists its main skills and the work required in five quality areas: correctness, performance, maintainability, security, and production readiness.

| # | Project | Main skills |
|---|---|---|
| 1 | Generic Collections Library | Generics, data structures |
| 2 | Custom Dependency Injection Container | Reflection, design patterns |
| 3 | Asynchronous Web Crawler | Async/await, concurrency |
| 4 | High-Performance File Parser | Span, memory optimization |
| 5 | Custom LINQ Query Engine | Expression trees, LINQ |
| 6 | Roslyn Static Code Analyzer | Compiler engineering |
| 7 | Enterprise Banking API | ASP.NET Core, EF Core, security |
| 8 | Distributed E-Commerce Platform | Microservices, messaging |
| 9 | Cloud-Native CI/CD Platform | Docker, Kubernetes, pipelines |
| 10 | High-Performance Message Processing Engine | Concurrency, profiling, architecture |

## Coverage for each project

### 1. Generic Collections Library

Main skills: generics, data structures, equality comparers, `IEnumerable<T>` contracts.

- **Correctness:** An xUnit test project covers growth, removal, enumeration, and detection of modification during enumeration. A property-based test runs random operation sequences with a fixed seed and compares the results with `List<T>`.
- **Performance:** A BenchmarkDotNet project compares `Add`, indexer reads, and `Remove` with `List<T>` at 1,000 and 1,000,000 items, with allocation columns in each report.
- **Maintainability:** A README lists the public API. An architecture note explains the array growth strategy. Every public member has an XML doc comment.
- **Security:** Negative capacities are rejected. Growth is capped so that a caller cannot request an unbounded allocation. The docs state that the collection is not thread-safe.
- **Production readiness:** A NuGet package build includes SourceLink and symbol packages. A CI workflow runs the tests on every push. A release checklist names the rollback step, which is to deprecate the bad version and republish the previous one.

### 2. Custom Dependency Injection Container

Main skills: reflection, constructor selection, service lifetimes, the Factory Method pattern.

- **Correctness:** Tests cover singleton, scoped, and transient lifetimes. A test with a circular dependency expects a descriptive exception. Another test checks constructor selection when a type has several constructors.
- **Performance:** A benchmark resolves a 10-level dependency graph and compares the result with `Microsoft.Extensions.DependencyInjection`. Compiled activators are cached, and the benchmark reports allocations per resolve.
- **Maintainability:** An architecture note describes the registration, resolution, and lifetime modules. A console sample shows the container in a host with a composition root.
- **Security:** Assembly scanning is limited to an allow-listed set of assemblies. The container never loads an assembly from a user-supplied path. Resolution errors name the service type but not file system paths.
- **Production readiness:** Registrations are logged at startup. A startup health check validates the full dependency graph. The rollback is to switch the composition root back to Microsoft's container, which needs a one-line change.

### 3. Asynchronous Web Crawler

Main skills: async/await, `HttpClient`, `Channel<T>`, cancellation.

- **Correctness:** A fake `HttpMessageHandler` serves canned pages. Tests check that each URL is visited once, that the depth limit holds, and that cancellation stops the crawl within one second.
- **Performance:** A benchmark runs against a local test server at concurrency levels 4, 16, and 64 and reports pages per second. Memory is measured with a bounded channel.
- **Maintainability:** A design note describes the pipeline stages (frontier, fetch, parse, store). Interfaces separate the fetcher and the parser so each can be replaced in tests.
- **Security:** The crawler reads `robots.txt` and applies a per-host rate limit. It accepts only `http` and `https` URLs, blocks private and loopback address ranges to prevent server-side request forgery, and caps response size.
- **Production readiness:** Logs record each URL with its status code. Metrics report queue depth and error rate. A checkpoint file lets a crashed crawl resume. A runbook describes how to stop a crawl safely.

### 4. High-Performance File Parser

Main skills: `Span<T>`, `ReadOnlySpan<T>`, `ArrayPool<T>`, memory optimization.

- **Correctness:** Round-trip tests cover quoted commas, embedded newlines, empty fields, and a trailing newline at end of file. A seeded fuzz test compares the parser with a simple reference parser on generated input.
- **Performance:** A BenchmarkDotNet project parses a generated 1 GB CSV file with this parser and with a conventional `string.Split` implementation. The report shows allocations per row, and the target is near zero for the span-based path.
- **Maintainability:** A document explains the span lifetime rules and draws the parser state machine. The public API page includes a usage example.
- **Security:** Maximum field length and row length are enforced to prevent memory exhaustion. A malformed quote raises an error that gives the line number and not the file contents.
- **Production readiness:** A command-line tool returns distinct exit codes for success, bad input, and I/O failure. It logs progress every 100,000 rows. Streaming keeps memory flat for large files. A corpus of test files is kept in source control.

### 5. Custom LINQ Query Engine

Main skills: expression trees, `IQueryable<T>`, expression visitors, query translation.

- **Correctness:** Each supported operator is tested against LINQ to Objects on the same data. Tests also check deferred execution, meaning the query runs when it is enumerated and not when it is defined.
- **Performance:** A benchmark measures translation time and execution time for `Where` and `Select` over one million rows, compared with LINQ to Objects. Compiled expressions are cached by expression shape.
- **Maintainability:** An architecture note shows the provider, the expression visitor, and the translator. Each unsupported operator throws `NotSupportedException` with the operator name in the message.
- **Security:** Captured values are sent as parameters and never concatenated into a command string. A test passes strings that look like injected SQL and checks that they arrive unchanged as parameter values.
- **Production readiness:** Translated queries are logged at debug level. Evaluation has a timeout. A configuration flag switches the application back to LINQ to Objects.

### 6. Roslyn Static Code Analyzer

Main skills: syntax trees, semantic models, diagnostics, code fixes, analyzer packaging.

- **Correctness:** Analyzer tests use `Microsoft.CodeAnalysis.Testing` to check expected diagnostics and code fixes. Negative cases confirm that correct code produces no diagnostic.
- **Performance:** A benchmark measures analysis time on a 10,000-line project. The analyzer registers for specific syntax node kinds and avoids semantic model calls on nodes that do not need them.
- **Maintainability:** Each rule has a page with its ID, a description, a bad example, and a good example. The analyzer NuGet package layout is documented.
- **Security:** The analyzer never executes the code it analyzes and never reads files outside the project. A threat model describes the risk of a malicious analyzer package.
- **Production readiness:** Rule severity is configurable in `.editorconfig`. A CI job runs the analyzers and fails on new errors. Rule IDs are versioned, so a consumer can roll back by pinning the previous package version.

### 7. Enterprise Banking API

Main skills: ASP.NET Core, Entity Framework Core, authentication, authorization, security.

- **Correctness:** Integration tests use `WebApplicationFactory` and a real database in a Testcontainers container. They cover transfers, insufficient funds, and retries with the same idempotency key.
- **Performance:** A load test runs 500 concurrent transfers against a local instance. Query plans are checked, and indexes on account number and transaction date are confirmed to be used.
- **Maintainability:** An architecture document describes the accounts, transfers, and ledger modules. The OpenAPI document is generated from the code. Architecture Decision Records explain the ledger design.
- **Security:** Users authenticate with JWT bearer tokens issued through OpenID Connect. Policy-based authorization limits each user to their own accounts. Login is rate limited. Passwords are hashed by ASP.NET Core Identity, and connection secrets come from Azure Key Vault or user secrets.
- **Production readiness:** Health checks cover the database. Logs carry a correlation ID on every request. OpenTelemetry traces cover each request. A deploy script takes a database backup before it applies EF Core migrations, and a documented restore test confirms that the backup works.

### 8. Distributed E-Commerce Platform

Main skills: microservices, message brokers, sagas, the outbox pattern.

- **Correctness:** Contract tests check the messages that the order, inventory, and payment services exchange. Saga tests confirm that inventory is released when a payment fails. Idempotency tests send duplicate messages and check that each order is processed once.
- **Performance:** A load test sends orders through the message broker and records throughput per service and consumer lag.
- **Maintainability:** A service boundary document lists each service's responsibilities. An event catalog records each event schema and its version. A C4 diagram shows the containers.
- **Security:** Services authenticate to each other with tokens. Each service has broker credentials limited to its own queues. Container images contain no secrets.
- **Production readiness:** Docker Compose runs the full system locally. Kubernetes manifests define health probes for each service. Distributed tracing links each order across services. An alert fires when a dead-letter queue grows, and a runbook explains how to replay dead-lettered messages.

### 9. Cloud-Native CI/CD Platform

Main skills: Docker, Kubernetes, Helm, pipeline design, Infrastructure as Code.

- **Correctness:** Pipeline tests run unit tests, a container smoke test, and `helm lint` on every commit. A failing check blocks promotion to the next environment.
- **Performance:** The pipeline records total duration and cache hit rate. Multi-stage Docker builds are ordered so that the dependency layer is cached between builds, and build times are compared before and after that change.
- **Maintainability:** Pipeline templates live in one shared repository. Terraform modules document their inputs and outputs. A pipeline architecture document shows the stages and their gates.
- **Security:** Images are scanned for known vulnerabilities and signed before they are pushed. Secrets are read from Azure Key Vault and not stored as pipeline variables. Containers run as a non-root user.
- **Production readiness:** Helm values select a blue-green or canary rollout. Prometheus alerts fire on failed deployments. A Grafana dashboard shows deployment health. A rollback redeploys the previous image digest, and the team tests that rollback on a schedule.

### 10. High-Performance Message Processing Engine

Main skills: concurrency, profiling, architecture, backpressure.

- **Correctness:** Tests confirm that messages with the same partition key are processed in order. Handlers are idempotent, so at-least-once delivery does not change results. Fault injection tests confirm that no message is lost.
- **Performance:** Benchmarks measure messages per second and p99 latency at a fixed load. `dotnet-trace` and `dotnet-counters` profile each change, and the allocation rate is recorded before and after.
- **Maintainability:** An architecture document describes the pipeline stages and the threading model. Architecture Decision Records explain each tradeoff, including the bounded capacity of each channel.
- **Security:** Message size and schema are validated before deserialization. Bounded queues limit memory use, so a flood of messages cannot exhaust the process.
- **Production readiness:** Metrics report throughput, backlog, and processing latency. Shutdown drains in-flight messages before the process exits. A runbook describes how to recover after a crash in the middle of a batch.
