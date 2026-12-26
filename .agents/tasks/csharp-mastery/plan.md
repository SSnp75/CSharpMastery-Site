# C# Mastery Site: Implementation Plan

Source: `c:/Projects/CSharpMastery-Site/.agents/tasks/csharp-mastery-task.md` (approved specification, no separate design document).
Site root: `c:/Projects/CSharpMastery-Site`. Build tool: MkDocs 1.6.1 with mkdocs-material 9.8.3 from `.venv`. Target: .NET 10 SDK (10.0.302 is installed) and C# 14.

## 1. Pages

Exactly these 24 files under `c:/Projects/CSharpMastery-Site/docs/`. Each topic page's H1 is the topic name in section 4.

Non-topic pages:

- `docs/index.md`: home page. H1 `C# Mastery`. Core message, the five priority areas, and a short pointer to the learning path and topics.
- `docs/learning-path.md`: H1 `Learning Path`. The 12-phase table from the spec, with each topic named as a link to its page, and the note that this is a suggested progression, not a fixed schedule.
- `docs/projects.md`: H1 `Projects`. The 10-project table from the spec, then one H2 `Coverage for each project` listing the five required areas (correctness, performance, maintainability, security, production readiness) with a concrete example for each. No C# code on this page.
- `docs/references.md`: H1 `References`. Six bulleted official links from the spec. No C# code on this page.

Topic pages (level in brackets):

- `docs/topics/01-csharp-fundamentals.md` (Level 1)
- `docs/topics/02-object-oriented-programming.md` (Level 1)
- `docs/topics/03-advanced-type-system.md` (Level 1)
- `docs/topics/04-collections-and-data-structures.md` (Level 2)
- `docs/topics/05-linq-mastery.md` (Level 2)
- `docs/topics/06-delegates-events-functional-programming.md` (Level 2)
- `docs/topics/07-multithreading.md` (Level 3)
- `docs/topics/08-async-await-internals.md` (Level 3)
- `docs/topics/09-dotnet-memory-management.md` (Level 4)
- `docs/topics/10-high-performance-csharp.md` (Level 4)
- `docs/topics/11-clr-runtime-internals.md` (Level 4)
- `docs/topics/12-reflection-metaprogramming.md` (Level 5)
- `docs/topics/13-roslyn-compiler-development.md` (Level 5)
- `docs/topics/14-design-patterns-principles.md` (Level 6)
- `docs/topics/15-aspnet-core-mastery.md` (Level 7)
- `docs/topics/16-entity-framework-core-database-engineering.md` (Level 7)
- `docs/topics/17-distributed-systems.md` (Level 8)
- `docs/topics/18-cloud-native-dotnet-devops.md` (Level 8)
- `docs/topics/19-testing-security-engineering.md` (Level 9)
- `docs/topics/20-advanced-engineering-system-design.md` (Level 10)

## 2. Navigation

Add this `nav:` key to `mkdocs.yml`, after the existing `markdown_extensions` block. Keep the existing `site_name`, `theme`, and `markdown_extensions` keys unchanged. Level headings are quoted because they contain a colon.

```yaml
nav:
  - Home: index.md
  - Learning Path: learning-path.md
  - Topics:
      - "LEVEL 1: C# LANGUAGE FOUNDATIONS":
          - C# Fundamentals: topics/01-csharp-fundamentals.md
          - Object-Oriented Programming: topics/02-object-oriented-programming.md
          - Advanced Type System: topics/03-advanced-type-system.md
      - "LEVEL 2: ADVANCED C# PROGRAMMING":
          - Collections and Data Structures: topics/04-collections-and-data-structures.md
          - LINQ Mastery: topics/05-linq-mastery.md
          - Delegates, Events, and Functional Programming: topics/06-delegates-events-functional-programming.md
      - "LEVEL 3: CONCURRENCY AND ASYNCHRONOUS PROGRAMMING":
          - Multithreading: topics/07-multithreading.md
          - Async/Await Internals: topics/08-async-await-internals.md
      - "LEVEL 4: MEMORY AND RUNTIME INTERNALS":
          - .NET Memory Management: topics/09-dotnet-memory-management.md
          - High-Performance C#: topics/10-high-performance-csharp.md
          - CLR and Runtime Internals: topics/11-clr-runtime-internals.md
      - "LEVEL 5: METAPROGRAMMING AND COMPILER ENGINEERING":
          - Reflection and Metaprogramming: topics/12-reflection-metaprogramming.md
          - Roslyn and Compiler Development: topics/13-roslyn-compiler-development.md
      - "LEVEL 6: SOFTWARE DESIGN AND ARCHITECTURE":
          - Design Patterns and Principles: topics/14-design-patterns-principles.md
      - "LEVEL 7: ENTERPRISE .NET DEVELOPMENT":
          - ASP.NET Core Mastery: topics/15-aspnet-core-mastery.md
          - Entity Framework Core and Database Engineering: topics/16-entity-framework-core-database-engineering.md
      - "LEVEL 8: DISTRIBUTED SYSTEMS AND CLOUD":
          - Distributed Systems: topics/17-distributed-systems.md
          - Cloud-Native .NET and DevOps: topics/18-cloud-native-dotnet-devops.md
      - "LEVEL 9: SOFTWARE QUALITY AND SECURITY":
          - Testing and Security Engineering: topics/19-testing-security-engineering.md
      - "LEVEL 10: EXPERT AND ARCHITECT-LEVEL MASTERY":
          - Advanced Engineering and System Design: topics/20-advanced-engineering-system-design.md
  - Projects: projects.md
  - References: references.md
```

Nav labels drop the spec's numbering. The topic H1 matches the nav label exactly.

## 3. Topic page template

Every topic page follows this skeleton. H2 headings appear in this order and no other H2 headings appear.

````text
# <Topic name, exactly as in section 4>

## Concept
Two to four paragraphs of prose. No code blocks.

## Syntax
One `text` fenced block with the grammar form, written with angle-bracket placeholders such as `<access-modifier> class <name>`. Then up to five sentences on the rules. This block is a grammar form, not a program, so it uses the `text` fence and is not compiled.

## Use cases

### <H3 from the outline in section 4>
One to three sentences. Include the version note when the feature needs one, for example "Requires C# 12 (.NET 8)." The version note belongs in this explanation paragraph.
Optional requirement line, only when the example needs a NuGet package, a project template, a project setting, or a non-C# artifact (see section 5).

```csharp
// Complete, self-contained program.
```

**Expected output**

```text
<exact stdout, or the exact return value printed by the program>
```

(Repeat the H3 block for each use case.)

## Common pitfalls
Bulleted list. Each bullet names one mistake, the observable symptom, and the fix. Prose only, no code blocks.

## Mastery challenge
The challenge sentence from the spec, copied verbatim. No other text.
````

## 4. Page outlines

Rule used to split the spec bullets into H3 headings:

- A spec bullet with one item becomes one H3.
- A bullet with a comma-separated list, or a colon followed by a list, gets one H3 per listed item. The H3 uses the item name alone. If the colon-list has only one item, the H3 keeps the full bullet text, for example `Infrastructure as Code: Terraform`.
- Two terms joined by "and" or "vs." that name one concept stay one H3, for example `Classes and objects`.
- A parenthetical stays inside the item it modifies, for example `Unit testing (xUnit, NUnit, MSTest)`.
- Category labels from the spec (`Creational:`, `Structural:`, `Behavioral:`, `Advanced architecture:`, `Testing:`, `Security:`) are dropped from H3 text. The items keep their names.
- Every C# identifier in an H3 goes in backticks.
- Spec wording "IL inspection" becomes `CIL inspection` (see section 7).
- Every H3 below sits under the H2 `## Use cases`. Topic pages have no other H3 headings.

Numbers below are for reference only and do not appear in the page.

**topics/01-csharp-fundamentals.md: C# Fundamentals** (Level 1)
1. C# architecture and ecosystem
2. .NET SDK
3. .NET runtime
4. .NET CLI
5. Compilation process
6. Common Intermediate Language (CIL)
7. Common Language Runtime (CLR)
8. just-in-time (JIT) compilation
9. Variables and constants
10. Built-in data types
11. Value types vs. reference types
12. Operators and expressions
13. Type conversion and casting
14. Boxing and unboxing
15. Conditional statements
16. Loops and iteration
17. Methods and parameters
18. Named and optional arguments
19. `ref`
20. `out`
21. `in`
22. Exception handling
23. Namespaces and assemblies
24. Nullable value and reference types

Mastery challenge: Explain exactly what happens from writing C# source code to executing the compiled program.

**topics/02-object-oriented-programming.md: Object-Oriented Programming** (Level 1)
1. Classes and objects
2. Constructors
3. Constructor chaining
4. Static constructors
5. Encapsulation
6. Abstraction
7. Inheritance
8. Polymorphism
9. Method overloading and overriding
10. Virtual and abstract methods
11. Interfaces
12. Explicit interface implementation
13. Sealed classes
14. Partial classes
15. Properties and indexers
16. Records
17. Structs
18. Composition vs. inheritance
19. Object equality and identity
20. SOLID principles

Mastery challenge: Design a modular banking application using SOLID principles.

**topics/03-advanced-type-system.md: Advanced Type System** (Level 1)
1. Value types and reference types
2. Generics
3. Generic constraints
4. Covariance and contravariance
5. Delegates
6. Multicast delegates
7. Events
8. Anonymous methods
9. Lambda expressions
10. Tuples
11. Records and record structs
12. Pattern matching
13. Discriminated-union-style modeling
14. Operator overloading
15. User-defined conversions
16. Extension methods and extension members
17. Type inference
18. Nullable reference type analysis

Mastery challenge: Build a reusable, strongly typed event-processing framework.

**topics/04-collections-and-data-structures.md: Collections and Data Structures** (Level 2)
1. Arrays and multidimensional arrays
2. `List<T>`
3. `Dictionary<TKey,TValue>`
4. `HashSet<T>`
5. `SortedDictionary<TKey,TValue>`
6. Queues and stacks
7. Linked lists
8. Immutable collections
9. Concurrent collections
10. Custom collections
11. `IEnumerable<T>`
12. `ICollection<T>`
13. `IList<T>`
14. `IReadOnlyList<T>`
15. `IAsyncEnumerable<T>`
16. Custom iterators
17. `yield return`
18. Equality comparers
19. Hashing algorithms
20. Collection performance analysis

Mastery challenge: Implement your own generic dictionary and analyze its performance.

**topics/05-linq-mastery.md: LINQ Mastery** (Level 2)
1. LINQ architecture
2. Query syntax vs. method syntax
3. Filtering and projection
4. Sorting and grouping
5. Joins and group joins
6. Aggregation
7. Deferred execution
8. Immediate execution
9. Lazy evaluation
10. IEnumerable vs. IQueryable
11. Expression trees
12. Custom LINQ operators
13. LINQ performance
14. Query optimization
15. LINQ with Entity Framework Core

Mastery challenge: Build a custom LINQ provider for a simple data source.

**topics/06-delegates-events-functional-programming.md: Delegates, Events, and Functional Programming** (Level 2)
1. `Func<>`
2. `Action<>`
3. `Predicate<>`
4. Higher-order functions
5. Closures
6. Captured variables
7. Pure functions
8. Immutability
9. Function composition
10. Event-driven programming
11. Observer pattern
12. Reactive programming
13. Reactive Extensions (Rx)
14. Functional error handling
15. Railway-oriented programming

Mastery challenge: Implement a reactive notification system.

**topics/07-multithreading.md: Multithreading** (Level 3)
1. Processes vs. threads
2. Thread lifecycle
3. ThreadPool
4. Task Parallel Library
5. Parallel loops
6. Race conditions
7. Critical sections
8. Locks
9. `Monitor`
10. `Mutex`
11. `SemaphoreSlim`
12. `ReaderWriterLockSlim`
13. Atomic operations
14. `Interlocked`
15. `Volatile`
16. Deadlocks
17. Livelocks
18. Thread starvation
19. Thread-safe collections
20. Concurrent algorithms
21. Memory ordering

Mastery challenge: Build a thread-safe job scheduler.

**topics/08-async-await-internals.md: Async/Await Internals** (Level 3)
1. Asynchronous programming models
2. `Task`
3. `Task<T>`
4. `ValueTask<T>`
5. `async` and `await`
6. Compiler-generated state machines
7. `SynchronizationContext`
8. `TaskScheduler`
9. `ExecutionContext`
10. `ConfigureAwait`
11. `CancellationToken`
12. Cancellation propagation
13. Exception propagation
14. `Task.WhenAll`
15. `Task.WhenAny`
16. Async streams
17. Async disposal
18. `IAsyncDisposable`
19. Channels
20. Producer-consumer patterns
21. Backpressure
22. Structured concurrency concepts

Mastery challenge: Build a high-throughput asynchronous file-processing pipeline.

**topics/09-dotnet-memory-management.md: .NET Memory Management** (Level 4)
1. Stack vs. heap
2. Managed heap
3. Object allocation
4. Garbage collection
5. GC generations
6. Large Object Heap
7. Pinned Object Heap
8. Garbage collection modes
9. Finalization
10. `IDisposable`
11. Dispose pattern
12. `using` declarations
13. Weak references
14. Object pooling
15. Memory leaks
16. Allocation profiling
17. GC performance tuning

Mastery challenge: Diagnose and eliminate excessive allocations in an application.

**topics/10-high-performance-csharp.md: High-Performance C#** (Level 4)
1. `Span<T>`
2. `ReadOnlySpan<T>`
3. `Memory<T>`
4. `ReadOnlyMemory<T>`
5. `ref struct`
6. `ref readonly`
7. `scoped`
8. `stackalloc`
9. `ArrayPool<T>`
10. `MemoryPool<T>`
11. Zero-allocation programming
12. SIMD
13. Vectorization
14. `System.Numerics`
15. Unsafe code
16. Pointers
17. Fixed buffers
18. Native memory
19. P/Invoke
20. Hardware intrinsics
21. BenchmarkDotNet
22. Profiling
23. Cache locality
24. Performance tradeoffs

Mastery challenge: Build a high-performance CSV parser using spans and benchmark it against a conventional implementation.

**topics/11-clr-runtime-internals.md: CLR and Runtime Internals** (Level 4)
1. Common Language Runtime
2. Common Intermediate Language
3. Metadata
4. Assemblies
5. Assembly loading
6. `AssemblyLoadContext`
7. JIT compilation
8. Tiered compilation
9. ReadyToRun
10. Native AOT
11. Runtime type system
12. Method dispatch
13. Virtual method tables
14. Generic type specialization
15. Exception handling internals
16. Garbage collector internals
17. Runtime diagnostics
18. CIL inspection
19. Disassembly

Mastery challenge: Explain how a virtual method call executes at runtime and inspect its generated machine code.

**topics/12-reflection-metaprogramming.md: Reflection and Metaprogramming** (Level 5)
1. Reflection API
2. Runtime type inspection
3. Custom attributes
4. Attribute processing
5. Dynamic invocation
6. Generic type construction
7. Expression trees
8. Expression compilation
9. Dynamic code generation
10. `Reflection.Emit`
11. `dynamic` keyword
12. Dynamic Language Runtime
13. Runtime plugin systems
14. Dependency injection through reflection
15. Serialization metadata
16. Trimming compatibility

Mastery challenge: Create a plugin architecture that discovers and loads components dynamically.

**topics/13-roslyn-compiler-development.md: Roslyn and Compiler Development** (Level 5)
1. Compiler architecture
2. Lexical analysis
3. Parsing
4. Abstract syntax trees
5. Syntax trees
6. Semantic models
7. Symbols
8. Compilation API
9. Roslyn analyzers
10. Code fixes
11. Source generators
12. Incremental generators
13. Custom compiler diagnostics
14. Code transformation
15. Static code analysis
16. Language specification
17. Compiler optimizations

Mastery challenge: Develop a Roslyn analyzer that detects a custom coding anti-pattern and provides an automated fix.

**topics/14-design-patterns-principles.md: Design Patterns and Principles** (Level 6)
1. `Singleton`
2. Factory Method
3. Abstract Factory
4. Builder
5. Prototype
6. Adapter
7. Bridge
8. Composite
9. Decorator
10. Facade
11. Proxy
12. Flyweight
13. Strategy
14. Observer
15. Command
16. Mediator
17. State
18. Template Method
19. Chain of Responsibility
20. Visitor
21. SOLID
22. DRY
23. KISS
24. YAGNI
25. Dependency inversion
26. Dependency injection
27. Inversion of control
28. Clean Architecture
29. Hexagonal Architecture
30. Onion Architecture
31. Domain-Driven Design
32. CQRS
33. Event Sourcing

Mastery challenge: Design an extensible e-commerce system using Clean Architecture and DDD.

**topics/15-aspnet-core-mastery.md: ASP.NET Core Mastery** (Level 7)
1. HTTP fundamentals
2. ASP.NET Core architecture
3. Middleware pipeline
4. Dependency injection
5. Configuration
6. Options pattern
7. Logging
8. Minimal APIs
9. Controllers
10. Model binding
11. Model validation
12. Filters
13. Authentication
14. Authorization
15. JWT
16. OAuth 2.0
17. OpenID Connect
18. API versioning
19. Rate limiting
20. Caching
21. Background services
22. SignalR
23. gRPC
24. WebSockets
25. API security
26. OpenAPI
27. Performance optimization

Mastery challenge: Build a secure, scalable REST API with authentication, authorization, caching, and observability.

**topics/16-entity-framework-core-database-engineering.md: Entity Framework Core and Database Engineering** (Level 7)
1. ORM architecture
2. `DbContext` lifecycle
3. Change tracking
4. Entity relationships
5. Fluent API
6. Migrations
7. LINQ-to-SQL translation
8. Query optimization
9. Eager loading
10. Lazy loading
11. Explicit loading
12. Transactions
13. Optimistic concurrency
14. Connection pooling
15. Compiled queries
16. Raw SQL
17. Indexing
18. Database normalization
19. SQL performance
20. Repository pattern tradeoffs
21. Unit of Work
22. Distributed transactions

Mastery challenge: Build a database-backed order management system with concurrency control.

**topics/17-distributed-systems.md: Distributed Systems** (Level 8)
1. Monolith vs. microservices
2. Service-oriented architecture
3. REST
4. gRPC
5. RabbitMQ
6. Kafka
7. Event-driven architecture
8. Eventual consistency
9. Distributed transactions
10. Saga pattern
11. Outbox pattern
12. Idempotency
13. Retry policies
14. Circuit breakers
15. Bulkheads
16. Service discovery
17. Distributed caching (Redis)
18. Distributed tracing
19. Fault tolerance
20. CAP theorem
21. Horizontal scaling

Mastery challenge: Build an event-driven order-processing system using multiple .NET services.

**topics/18-cloud-native-dotnet-devops.md: Cloud-Native .NET and DevOps** (Level 8)
1. Docker
2. Multi-stage Docker builds
3. Container security
4. Kubernetes
5. Helm
6. GitHub Actions
7. Azure DevOps
8. Automated testing pipelines
9. Infrastructure as Code: Terraform
10. Azure App Service
11. Azure Functions
12. Azure Container Apps
13. Azure Kubernetes Service
14. Azure Service Bus
15. Azure Key Vault
16. OpenTelemetry
17. Prometheus
18. Grafana
19. Centralized logging
20. Health checks
21. Blue-green deployments
22. Canary deployments
23. Rollback strategies

Mastery challenge: Deploy a containerized ASP.NET Core microservices application with automated testing, monitoring, and CI/CD.

**topics/19-testing-security-engineering.md: Testing and Security Engineering** (Level 9)
1. Unit testing (xUnit, NUnit, MSTest)
2. Mocking
3. Test doubles
4. Integration testing
5. End-to-end testing
6. Contract testing
7. Property-based testing
8. Mutation testing
9. Load testing
10. Stress testing
11. Benchmark testing
12. Testcontainers
13. TDD
14. BDD
15. Secure coding principles
16. OWASP Top 10
17. SQL injection prevention
18. Cross-site scripting prevention
19. CSRF protection
20. Authentication security
21. Authorization policies
22. Cryptography fundamentals
23. Encryption and hashing
24. Secrets management
25. Certificate management
26. Secure API design
27. Threat modeling
28. Supply-chain security

Mastery challenge: Build a secure API with comprehensive automated security and integration tests.

**topics/20-advanced-engineering-system-design.md: Advanced Engineering and System Design** (Level 10)
1. Large-scale system architecture
2. High-throughput processing
3. Low-latency programming
4. Lock-free programming
5. Concurrent data structures
6. Memory models
7. Performance engineering
8. Profiling production applications
9. Distributed consistency
10. Fault-tolerant architecture
11. Resilience engineering
12. Capacity planning
13. Database sharding
14. Event-driven architecture at scale
15. System observability
16. Runtime debugging
17. Production incident analysis
18. Technical decision records
19. Architecture tradeoff analysis
20. Library and framework design
21. Public API design
22. Backward compatibility
23. Versioning strategies
24. Technical leadership

Mastery challenge: Design, implement, benchmark, deploy, and operate a production-grade distributed system.

Note on spec wording: the Level 9 and Level 10 pages list the spec items exactly. Concept prose on topic 18 covers the learner's Python, Docker, pytest, and CI/CD background, with a comparison in prose only. The Microsoft note under topic 10 goes in its Concept section as prose, not as an H3.

## 5. Example conventions

Target: .NET 10 (LTS) with C# 14. Checked against learn.microsoft.com: "What's new in C# 14" states that C# 14 ships with .NET 10, and the "C# Programming Concepts" page resolved at its canonical URL. The local SDK is 10.0.302.

Program shape:

- Every `csharp` block is a complete file. Console examples use top-level statements and need no other file.
- The project is a default `dotnet new console` for net10.0. Its implicit usings cover `System`, `System.Collections.Generic`, `System.IO`, `System.Linq`, `System.Net.Http`, `System.Threading`, and `System.Threading.Tasks`. Do not add `using` lines for those seven namespaces.
- Any other namespace gets an explicit `using` line. Examples: `System.Text`, `System.Reflection`, `System.Linq.Expressions`, `System.Runtime.CompilerServices`, `System.Numerics`, `System.Buffers`, `System.Runtime.InteropServices`.
- Nullable reference types are enabled. Examples must compile with zero warnings. Demonstrations of warnings or errors belong in prose or in a `text` block, never in a `csharp` block.
- Each example stands alone. No shared helper files and no dependence on earlier examples.
- Examples are deterministic. Do not print wall-clock times, durations, GUIDs, random values without a fixed seed, thread IDs, memory addresses, machine paths, or full runtime version strings. Print `Environment.Version.Major` when a runtime version is needed.
- Threaded examples join or await all work before printing. Output order must not depend on scheduling.
- Examples do not read standard input, make network calls, or run forever. Examples that touch files use a temp file under `Path.GetTempPath()` and delete it before exit.
- Locale-sensitive output (dates, decimals, currency) uses `CultureInfo.InvariantCulture` or integers only.
- Exceptions are caught and printed. An unhandled exception is a failure.
- Use zero `Console.ReadKey` or `Console.ReadLine` calls.
- Culture and formatting: use `ToString(CultureInfo.InvariantCulture)` for floats.

Requirement line:

- When an example needs a NuGet package, a project template, a project setting, or a non-C# artifact, the line directly above its fence starts with `Requires` and names the requirement exactly. Use these forms:
  - `Requires NuGet package `Name` version X.Y.Z.` The version is the one the example was built against. Record it at build time.
  - `Requires ASP.NET Core project (dotnet new web).`
  - `Requires class library project with a reference to `Microsoft.CodeAnalysis.CSharp` version X.Y.Z.` (for analyzer and source generator examples)
  - `Requires xUnit test project (dotnet new xunit).`
  - `Requires `<AllowUnsafeBlocks>true</AllowUnsafeBlocks>` in the project file.`
  - `Requires Release build (dotnet run -c Release).` (BenchmarkDotNet)
  - `Output is not diffed: <reason>.` when the output depends on the machine or environment. The `Output is not diffed` form is only for BenchmarkDotNet tables, load and stress runs, Testcontainers, Docker, Kubernetes, Helm, cloud, and network-dependent code.
- Examples that need a non-C# artifact use a fence language tag: `dockerfile`, `yaml`, `hcl` (Terraform), `bash`, `powershell`, `sql`, `json`, or `xml`.
- Version notes live in the explanation sentence, not in the requirement line. Example: "Requires C# 12 (.NET 8)." Use the version in which the feature first shipped. Known versions to use:
  - Raw string literals: C# 11 (.NET 7).
  - `required` members: C# 11 (.NET 7).
  - Primary constructors: C# 12 (.NET 8).
  - Collection expressions: C# 12 (.NET 8).
  - `params` collections: C# 13 (.NET 9).
  - `System.Threading.Lock` and the `lock` statement on it: C# 13 (.NET 9).
  - Extension members (`extension` blocks): C# 14 (.NET 10).
  - `field` keyword in properties: C# 14 (.NET 10).
  - Null-conditional assignment: C# 14 (.NET 10).
  - Implicit conversions for `Span<T>` and `ReadOnlySpan<T>`: C# 14 (.NET 10).
  - `partial` events and constructors: C# 14 (.NET 10).
  - User-defined compound assignment operators: C# 14 (.NET 10).
  - Features from earlier releases that have no version note in the spec, such as records (C# 9) and pattern matching (C# 7 onward), name their introducing version.

Verification modes used by the harness (section 9, item 1):

- Console: `dotnet build -warnaserror`, then `dotnet run`. Exit code must be 0. Stdout must equal the next `text` block after `**Expected output**`, after normalizing CRLF to LF and trimming trailing whitespace on each line.
- Output not diffed: build and run. Exit code must be 0. Stdout is not compared.
- ASP.NET Core: `dotnet build -warnaserror` only. Start the app and call it with `curl.exe` when the example is a server. Paste the exact response body into the Expected output block and state the request in the explanation. Coder records whether the request was run.
- Class library (analyzers, source generators): `dotnet build` in a class library project. The harness collects lines matching `: warning <ID>:` or `: error <ID>:` from the build output, shortens each path to the file name, and compares them to the Expected output block. The Expected output block contains those lines exactly.
- xUnit: `dotnet test`. The harness compares the `Passed!` or `Failed!` summary line with the `Duration` part removed. The example's test file is the only `.cs` file in the project. The harness deletes the template's `UnitTest1.cs` and the `<Using Include="Xunit" />` item from the project file, so the example's explicit `using Xunit;` is the only one.
- Non-C# fences: not executed. Their Expected output block holds the observable result of the stated command. When the tool is unavailable in this environment (Docker, Kubernetes, Helm, Terraform, cloud CLIs), the example is not executed, and the coder lists it as "not executed" in the build-step report.

Syntax blocks are `text` fences. They are grammar forms and are not compiled. Do not use `csharp` for them.

## 6. Writing rules

- American English.
- Plain sentences. One idea per sentence. Active voice where possible.
- No em dashes. Use periods, commas, or parentheses.
- No placeholder text. No `TODO`, `TBD`, `coming soon`, `lorem ipsum`, or "placeholder" anywhere in site files.
- Every C# identifier and generic type name in prose is in backticks: `List<T>`, `Task.WhenAll`, `ref`, `IDisposable`.
- Every H3 heading in the Use cases section that names a C# identifier uses backticks.
- Do not use these words: delve, leverage, robust, landscape, pivotal, foster, seamless, unlock, journey.
- Use the terms in section 7 exactly. Do not switch to a variant in the same page or across pages.
- Internal links point only to the 24 pages in section 1, with relative paths.
- Learning-path, projects, references, and index pages have prose and tables only, except that the index page may have no code.
- Common pitfalls bullets are prose. Do not place code blocks in that section.

## 7. Glossary

Preferred term first. Variants to avoid follow the arrow.

| Concept | Preferred term | Avoid |
|---|---|---|
| Stored value whose type is a struct or enum | value type | primitive type, value-type object |
| Type stored by reference | reference type | object type, ref type |
| Keyword types such as `int` and `string` | built-in data type | primitive type, keyword type |
| Microsoft runtime that executes CIL | Common Language Runtime (CLR), then CLR | runtime engine, VM, virtual machine |
| Intermediate language in assemblies | Common Intermediate Language (CIL) | IL, MSIL, bytecode. Exception: the spec's "IL inspection" is renamed `CIL inspection` in the outline. |
| Compiling CIL to machine code at run time | just-in-time (JIT) compilation | JIT compile (as a verb), JIT-ing |
| Compiling before run time | ahead-of-time (AOT) compilation; Native AOT for the .NET feature | AOT-compiled runtime |
| Memory reclamation component | garbage collector (GC) | GC engine |
| Memory reclamation process | garbage collection | GC cycle when the process is meant |
| Memory for reference-type objects | managed heap | managed memory, the heap (when the managed heap is meant) |
| Heap for objects of 85,000 bytes or more | Large Object Heap (LOH) | large heap |
| Heap for pinned objects | Pinned Object Heap (POH) | pinned heap |
| Per-call memory for locals | stack | call stack (when the stack for locals is meant) |
| Unit of work for a thread of execution | thread; process for the OS unit | task for a thread |
| Asynchronous unit of work | `Task` and `Task<T>` | future, promise |
| Method marked `async` | asynchronous method | async function |
| Anonymous function syntax with `=>` | lambda expression | lambda function |
| Type-safe function reference | delegate | function pointer (that term means a different thing), callback |
| Notification member declared with `event` | event | event handler (the event itself) |
| Method that handles an event | event handler | callback |
| `T` in a declaration | type parameter | generic parameter |
| Type substituted for `T` | type argument | generic argument |
| Restrictions on a type parameter | generic constraint | generic restriction |
| Pure function with no side effects | pure function | pure method |
| Function that takes or returns a function | higher-order function | HOF |
| Variable captured by a lambda or local function | captured variable | lambda capture |
| Lambda or local function plus its captured state | closure | lambda closure |
| LINQ execution that waits until enumeration | deferred execution | lazy execution |
| Execution forced by `ToList`, `ToArray`, or similar | immediate execution | eager execution |
| General postponement of computation | lazy evaluation | deferred execution (for the general concept) |
| Query expression represented as data | expression tree | lambda tree |
| Metadata attached to code | attribute | annotation, decorator (in C#) |
| Runtime inspection of types and members | reflection; Reflection API for the library | introspection (for the same meaning) |
| Dependency injection principle | dependency injection (DI) | IoC container (for the principle), dependency resolution |
| Control flow principle | inversion of control (IoC) | DI (for the principle) |
| Dependency direction rule | dependency inversion | dependency injection (for the rule) |
| Resource cleanup interface | `IDisposable` and `IAsyncDisposable` | disposable (as a noun for the interface) |
| Pattern for `Dispose` with a finalizer | Dispose pattern | Dispose method (for the pattern) |
| Object finalizer | finalization; finalizer | destructor (in C# context) |
| Nullable reference type | nullable reference type | nullable ref |
| Nullable value type | nullable value type; `Nullable<T>` | nullable struct |
| Language-level record type | record; record struct for the struct form | record class (except when contrasting) |
| Type inferred by the compiler from usage | type inference | implicit typing (except for `var` syntax) |
| Pattern-based type test and destructuring | pattern matching | switch matching |
| Compile-time type union modeled in C# | discriminated-union-style modeling | discriminated unions (as a C# feature) |
| Caching of reusable objects | object pooling | object reuse |
| Array-pool API | `ArrayPool<T>` | array pool (as a class name) |
| Reference to an object the GC may collect | weak reference | weak ref |
| Hardware vector API | hardware intrinsics; SIMD for the technique | intrinsic functions (for this concept) |
| Concurrency primitive for mutual exclusion | lock; `Monitor` for the type | mutex (for the in-process lock) |
| Cross-process mutex | `Mutex` | lock (for the cross-process object) |
| Race condition | race condition | data race (when the race condition is meant) |
| Deadlock | deadlock | hang |
| Livelock | livelock | spin lock (a different concept) |
| Thread starvation | thread starvation | starvation (on its own) |
| Thread-safe collections | thread-safe collections; concurrent collections for `System.Collections.Concurrent` | concurrent containers |
| Mastery challenge | mastery challenge | exercise, project task |
| Event-driven messaging system | message broker | queue server |
| Service-to-service messaging | message broker | bus (except for Azure Service Bus product name) |
| Microservice | microservice | micro-service |
| Monolithic application | monolith | monolithic app |
| Retry plus idempotent operation | idempotency | safe retry |
| Circuit breaker pattern | circuit breaker | circuit-breaker |
| Database entry point | `DbContext` | context (alone) |
| Object-relational mapper | object-relational mapper (ORM) | data mapper |
| Change tracking in EF Core | change tracking | dirty tracking |
| Unit of Work pattern | Unit of Work | UoW |
| Repository pattern | repository pattern | repo pattern |
| Container image build | Docker build; multi-stage Docker build | docker build (in prose headings) |
| Continuous integration and continuous delivery | CI/CD | CICD, CI-CD |
| Infrastructure as code | Infrastructure as Code | IaC (except in parentheses after the full term) |

## 8. Assumptions

1. Target framework: .NET 10 (LTS) with C# 14. The SDK on this machine is 10.0.302 and 9.0.316. Examples target `net10.0`. Version notes name the earliest version that ships each feature.
2. The existing `mkdocs.yml` (site name `C# Mastery`, theme `material`, and the seven markdown extensions) stays. The only change is the `nav:` key. I did not read the sibling `PythonMastery-Site` `mkdocs.yml`, so I did not confirm that its mkdocs-material version matches. The existing `requirements.txt` and `.venv` (mkdocs 1.6.1, mkdocs-material 9.8.3) are the stack used.
3. Navigation labels equal the H1 topic names. Numbering from the spec ("1. C# Fundamentals") is dropped from the labels and the H1s.
4. Level subsection labels in the nav use the spec's level headings verbatim, including capital letters.
5. H3 split rule in section 4 applies to all 20 topic pages. Where the spec writes a colon-list with one item (`Infrastructure as Code: Terraform`), the full bullet text is the H3.
6. Spec wording "IL inspection" becomes `CIL inspection` so the glossary term is used throughout.
7. The spec's "Mastery challenge" texts are copied verbatim, including "deploy" and "operate" in challenges 18 and 20. The site is a local build and is not deployed. The challenges describe what the learner builds, not what this project does.
8. The "C# Programming Concepts" reference has no URL in the spec. I use `https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/`. It resolved to a page titled "C# Programming Concepts" during this planning step (canonical URL matched). The other five links come from the spec. I did not fetch them during this planning step.
9. Syntax sections use grammar forms in `text` fences. These are not complete programs and are not compiled. This is the only exception to "every code example is compiled".
10. Examples for Docker, Kubernetes, Helm, Terraform, GitHub Actions, Azure services, OpenTelemetry, Prometheus, Grafana, RabbitMQ, Kafka, Redis, and SQL are non-C# artifacts. They are illustrative and not executed unless the tool is installed in this environment. The coder lists each unexecuted example in the report. No cloud resources are created, and nothing is pushed or published.
11. Examples that depend on the machine (BenchmarkDotNet, load and stress tests, Testcontainers) print only deterministic lines. Their Expected output shows those lines. BenchmarkDotNet's results table is not in the Expected output, and the explanation says so.
12. Pages that run ASP.NET Core or class-library examples are verified by build plus whatever the coder runs manually. The Expected output for a server example is the response body from a real `curl.exe` call, when the coder runs it. Otherwise the example is listed as build-only in the report.
13. Analyzer and source generator examples live in a class library project. Their Expected output is the diagnostic lines the build prints. This convention is local to the site.
14. Projects page: one table and five coverage bullets per project. No separate page per project and no code, because the spec gives no project specifications.
15. Learning-path page: the 12-phase table from the spec. Each phase names topic pages as links. The page says this is a suggested progression.
16. Home page: no code. The priority areas are an H2 numbered list linking to the relevant topic pages.
17. Tooling topics (Level 8, Level 9 testing items, Level 10) may show a small C# example plus a non-C# artifact. Each C# block still follows the requirement-line rules.
18. The verification harness and this plan are tooling. They live under `.agents/tasks/csharp-mastery/` and are committed with the site. They are not part of the 24 docs pages.
19. Git: the repository already exists on branch `main` with one commit (`c6ae6c0`, "chore: scaffold MkDocs Material site"). `git config user.name` is set. The coder commits locally only. No push, no worktree, no GitHub Pages.
20. Build output (`site/`) is already ignored by `.gitignore`.

## 9. Build sequence

Work in this order. Each item depends only on the items before it. Items 3 to 12 can run one after another in any order, but each item must finish before item 13.

- [ ] 1. Write the verification harness that runs every `csharp` block in the given pages and checks the page structure.
      Harness rules: section 5 (verification modes), section 3 (H2 order for topic pages), and section 6 (banned words). Output: one PASS or FAIL line per block. Exit code 1 if any FAIL.
      Files: `.agents/tasks/csharp-mastery/verify-examples.ps1` (new).
      Verify: run `pwsh -NoProfile -File .agents/tasks/csharp-mastery/verify-examples.ps1 -SelfTest`. Expected: a known-good sample block reports PASS, a deliberately wrong expected output reports FAIL, and the self-test exits 0 only when both outcomes are as expected.

- [ ] 2. Write the four non-topic pages: home, learning path, projects, and references. These pages have no nav entry yet, so MkDocs lists them as "not in nav" INFO messages and not warnings.
      Content: section 1 (page descriptions), section 6 (writing rules), section 7 (glossary terms), and the spec's priority areas, core message, 12-phase table, 10-project table, and six references.
      Files: `docs/index.md`, `docs/learning-path.md`, `docs/projects.md`, `docs/references.md` (new).
      Verify: `.venv\Scripts\mkdocs.exe build --strict` from `c:/Projects/CSharpMastery-Site` exits 0.

- [ ] 3. Write Level 1 topic pages (topics 01 to 03). Each page follows the template in section 3 and the outline in section 4. Every H3 from section 4 gets a use case with a `csharp` block and an Expected output block.
      Files: `docs/topics/01-csharp-fundamentals.md`, `docs/topics/02-object-oriented-programming.md`, `docs/topics/03-advanced-type-system.md` (new). Directory `docs/topics/` is created by the first write.
      Verify: `pwsh -NoProfile -File .agents/tasks/csharp-mastery/verify-examples.ps1 -Pages docs/topics/01-csharp-fundamentals.md,docs/topics/02-object-oriented-programming.md,docs/topics/03-advanced-type-system.md` exits 0 with every block PASS. Then `.venv\Scripts\mkdocs.exe build --strict` exits 0.

- [ ] 4. Write Level 2 topic pages (topics 04 to 06), same rules as item 3.
      Files: `docs/topics/04-collections-and-data-structures.md`, `docs/topics/05-linq-mastery.md`, `docs/topics/06-delegates-events-functional-programming.md` (new).
      Verify: harness on the three pages exits 0 with all blocks PASS. Then `.venv\Scripts\mkdocs.exe build --strict` exits 0.

- [ ] 5. Write Level 3 topic pages (topics 07 to 08), same rules.
      Files: `docs/topics/07-multithreading.md`, `docs/topics/08-async-await-internals.md` (new).
      Verify: harness on the two pages exits 0 with all blocks PASS. Then `.venv\Scripts\mkdocs.exe build --strict` exits 0.

- [ ] 6. Write Level 4 topic pages (topics 09 to 11), same rules. Benchmark and profiling examples use the "not diffed" form. Memory-management examples print counts from `GC.CollectionCount` only after forcing a deterministic collection, or print a value that does not depend on the collector's timing.
      Files: `docs/topics/09-dotnet-memory-management.md`, `docs/topics/10-high-performance-csharp.md`, `docs/topics/11-clr-runtime-internals.md` (new).
      Verify: harness on the three pages exits 0 with all blocks PASS or marked not diffed. Then `.venv\Scripts\mkdocs.exe build --strict` exits 0.

- [ ] 7. Write Level 5 topic pages (topics 12 to 13). Roslyn examples follow the class-library convention in section 5 for analyzers and source generators. Parsing and semantic-model examples are console programs with `Microsoft.CodeAnalysis.CSharp` referenced.
      Files: `docs/topics/12-reflection-metaprogramming.md`, `docs/topics/13-roslyn-compiler-development.md` (new).
      Verify: harness on the two pages exits 0. Then `.venv\Scripts\mkdocs.exe build --strict` exits 0.

- [ ] 8. Write the Level 6 topic page (topic 14). Each of the 33 H3s has a small console example. Design patterns use one console program per pattern. The advanced architecture H3s (SOLID through Event Sourcing) are short programs that show the principle in code.
      Files: `docs/topics/14-design-patterns-principles.md` (new).
      Verify: harness on the page exits 0 with all blocks PASS. Then `.venv\Scripts\mkdocs.exe build --strict` exits 0.

- [ ] 9. Write Level 7 topic pages (topics 15 to 16). ASP.NET Core examples use the web-project convention and include the request and response with `curl.exe` where the coder can run it. EF Core examples use SQLite in-memory connections and `ToQueryString()` for SQL output, and do not enable logging.
      Files: `docs/topics/15-aspnet-core-mastery.md`, `docs/topics/16-entity-framework-core-database-engineering.md` (new).
      Verify: harness on the two pages exits 0 for console and web blocks in build mode. Then `.venv\Scripts\mkdocs.exe build --strict` exits 0.

- [ ] 10. Write Level 8 topic pages (topics 17 to 18). Messaging, Redis, Kubernetes, Azure, Terraform, and CI/CD examples are non-C# artifacts or in-memory console simulations, as section 5 requires. Each non-C# block states its status in the requirement line.
      Files: `docs/topics/17-distributed-systems.md`, `docs/topics/18-cloud-native-dotnet-devops.md` (new).
      Verify: harness on the two pages exits 0 for the C# blocks. Then `.venv\Scripts\mkdocs.exe build --strict` exits 0.

- [ ] 11. Write the Level 9 topic page (topic 19). Testing examples are xUnit tests run with `dotnet test`. Security examples are console programs that show the secure version, plus `text` or non-C# artifacts where the spec's item is a configuration or tool.
      Files: `docs/topics/19-testing-security-engineering.md` (new).
      Verify: harness on the page exits 0. Then `.venv\Scripts\mkdocs.exe build --strict` exits 0.

- [ ] 12. Write the Level 10 topic page (topic 20). Examples are console programs and class libraries. Items about process, team, and governance (technical decision records, technical leadership) use a non-C# artifact such as a Markdown template in a `text` block.
      Files: `docs/topics/20-advanced-engineering-system-design.md` (new).
      Verify: harness on the page exits 0. Then `.venv\Scripts\mkdocs.exe build --strict` exits 0.

- [ ] 13. Add the `nav:` block from section 2 to `mkdocs.yml`, after the existing `markdown_extensions` block.
      Files: `mkdocs.yml` (modify).
      Verify: `.venv\Scripts\mkdocs.exe build --strict` from `c:/Projects/CSharpMastery-Site` exits 0 with no warnings. Confirm the output has no "not included in nav" INFO lines for the 24 pages.

- [ ] 14. Run full verification. Run the harness on all 24 pages, run the strict build, and confirm each of the 20 topic pages exists and appears in the nav.
      Commands: `pwsh -NoProfile -File .agents/tasks/csharp-mastery/verify-examples.ps1 -Pages (Get-ChildItem docs -Recurse -Filter *.md | ForEach-Object FullName)` and `.venv\Scripts\mkdocs.exe build --strict`.
      Verify: harness exits 0. Strict build exits 0. The report lists every page with its status, the list of not-executed examples, and the list of not-diffed examples.

- [ ] 15. Commit the site locally. Stage only `mkdocs.yml`, `docs/`, and `.agents/tasks/csharp-mastery/`. Do not stage `site/` or `.venv`. Do not push.
      Command: `git add mkdocs.yml docs .agents/tasks/csharp-mastery` then `git commit -m "docs: add C# mastery learning site"`.
      Verify: `git status --short` shows no staged or unstaged changes under `docs/`, `mkdocs.yml`, or `.agents/tasks/csharp-mastery/`. `git log -1 --stat` lists only those paths. Record the commit hash.

## Digest

Verified in this planning step:

- `c:/Projects/CSharpMastery-Site/mkdocs.yml`: 14 lines. Keys: `site_name: C# Mastery`, `theme: {name: material}`, `markdown_extensions` (admonition, pymdownx.details, pymdownx.superfences, pymdownx.highlight, pymdownx.tabbed with alternate_style, pymdownx.inlinehilite, attr_list, toc with permalink). No `nav:` key. Block to change: append `nav:` (section 2) after the last line, `      permalink: true`. Covered by `.venv\Scripts\mkdocs.exe build --strict` (item 13). Not built yet.
- `c:/Projects/CSharpMastery-Site/requirements.txt`: one line, `mkdocs-material`. No change. `.venv` has mkdocs 1.6.1 and mkdocs-material 9.8.3 (both read from the venv).
- `c:/Projects/CSharpMastery-Site/.gitignore`: `.venv/`, `site/`, `__pycache__/`. No change.
- `c:/Projects/CSharpMastery-Site/docs/`: exists and is empty. The 24 pages are new files.
- Git: branch `main`, one commit `c6ae6c0`, tracked files: `.agents/tasks/csharp-mastery-task.md`, `.gitignore`, `mkdocs.yml`, `requirements.txt`. Commit user name is set.
- .NET SDK: 10.0.302 and 9.0.316 in `C:\Program Files\dotnet\sdk`.
- learn.microsoft.com: "C# Programming Concepts" page resolved (canonical URL matches). "What's new in C# 14" states C# 14 ships with .NET 10.

Not yet verified (run in build steps):

- `dotnet new console`, `dotnet new web`, `dotnet new xunit`, and `dotnet new classlib` templates resolve and restore offline or online.
- Each `csharp` example compiles with zero warnings and matches its Expected output.
- `mkdocs build --strict` passes with the 24 pages and the nav.
- The remaining five reference links in `docs/references.md` load (only the spec's URLs are used; the C# Programming Concepts link is checked above).

New files (no existing block to change):

- `.agents/tasks/csharp-mastery/verify-examples.ps1`: harness (item 1). Covered by its own `-SelfTest` mode.
- `.agents/tasks/csharp-mastery/plan.md`: this plan.
- `docs/index.md`, `docs/learning-path.md`, `docs/projects.md`, `docs/references.md`: items 2 and 14.
- `docs/topics/01-...md` to `docs/topics/20-...md`: items 3 to 12. Covered by the harness plus the strict build.
