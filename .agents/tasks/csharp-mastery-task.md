# C# Mastery Website: Full Task

Build a complete C# mastery learning website covering every topic below. Each topic needs full detail, every use case with a working example, and the expected return values or outputs. Complete everything in one run. All permissions are granted; do not ask for approval.

Each topic page should include: concept explanation, syntax, all relevant use cases with runnable code examples, expected return values or console output, common pitfalls, and the topic's mastery challenge.

## LEVEL 1: C# LANGUAGE FOUNDATIONS

### 1. C# Fundamentals
- C# architecture and ecosystem
- .NET SDK, runtime, and CLI
- Compilation process
- CIL, CLR, and JIT compilation
- Variables and constants
- Built-in data types
- Value types vs. reference types
- Operators and expressions
- Type conversion and casting
- Boxing and unboxing
- Conditional statements
- Loops and iteration
- Methods and parameters
- Named and optional arguments
- ref, out, and in
- Exception handling
- Namespaces and assemblies
- Nullable value and reference types

Mastery challenge: Explain exactly what happens from writing C# source code to executing the compiled program.

### 2. Object-Oriented Programming
- Classes and objects
- Constructors
- Constructor chaining
- Static constructors
- Encapsulation
- Abstraction
- Inheritance
- Polymorphism
- Method overloading and overriding
- Virtual and abstract methods
- Interfaces
- Explicit interface implementation
- Sealed classes
- Partial classes
- Properties and indexers
- Records
- Structs
- Composition vs. inheritance
- Object equality and identity
- SOLID principles

Mastery challenge: Design a modular banking application using SOLID principles.

### 3. Advanced Type System
- Value types and reference types
- Generics
- Generic constraints
- Covariance and contravariance
- Delegates
- Multicast delegates
- Events
- Anonymous methods
- Lambda expressions
- Tuples
- Records and record structs
- Pattern matching
- Discriminated-union-style modeling
- Operator overloading
- User-defined conversions
- Extension methods and extension members
- Type inference
- Nullable reference type analysis

Mastery challenge: Build a reusable, strongly typed event-processing framework.

## LEVEL 2: ADVANCED C# PROGRAMMING

### 4. Collections and Data Structures
- Arrays and multidimensional arrays
- List<T>
- Dictionary<TKey,TValue>
- HashSet<T>
- SortedDictionary<TKey,TValue>
- Queues and stacks
- Linked lists
- Immutable collections
- Concurrent collections
- Custom collections
- IEnumerable<T>
- ICollection<T>
- IList<T>
- IReadOnlyList<T>
- IAsyncEnumerable<T>
- Custom iterators
- yield return
- Equality comparers
- Hashing algorithms
- Collection performance analysis

Mastery challenge: Implement your own generic dictionary and analyze its performance.

### 5. LINQ Mastery
- LINQ architecture
- Query syntax vs. method syntax
- Filtering and projection
- Sorting and grouping
- Joins and group joins
- Aggregation
- Deferred execution
- Immediate execution
- Lazy evaluation
- IEnumerable vs. IQueryable
- Expression trees
- Custom LINQ operators
- LINQ performance
- Query optimization
- LINQ with Entity Framework Core

Mastery challenge: Build a custom LINQ provider for a simple data source.

### 6. Delegates, Events, and Functional Programming
- Func<>
- Action<>
- Predicate<>
- Higher-order functions
- Closures
- Captured variables
- Pure functions
- Immutability
- Function composition
- Event-driven programming
- Observer pattern
- Reactive programming
- Reactive Extensions (Rx)
- Functional error handling
- Railway-oriented programming

Mastery challenge: Implement a reactive notification system.

## LEVEL 3: CONCURRENCY AND ASYNCHRONOUS PROGRAMMING

### 7. Multithreading
- Processes vs. threads
- Thread lifecycle
- ThreadPool
- Task Parallel Library
- Parallel loops
- Race conditions
- Critical sections
- Locks
- Monitor
- Mutex
- SemaphoreSlim
- ReaderWriterLockSlim
- Atomic operations
- Interlocked
- Volatile
- Deadlocks
- Livelocks
- Thread starvation
- Thread-safe collections
- Concurrent algorithms
- Memory ordering

Mastery challenge: Build a thread-safe job scheduler.

### 8. Async/Await Internals
- Asynchronous programming models
- Task
- Task<T>
- ValueTask<T>
- async and await
- Compiler-generated state machines
- SynchronizationContext
- TaskScheduler
- ExecutionContext
- ConfigureAwait
- CancellationToken
- Cancellation propagation
- Exception propagation
- Task.WhenAll
- Task.WhenAny
- Async streams
- Async disposal
- IAsyncDisposable
- Channels
- Producer-consumer patterns
- Backpressure
- Structured concurrency concepts

Mastery challenge: Build a high-throughput asynchronous file-processing pipeline.

## LEVEL 4: MEMORY AND RUNTIME INTERNALS

### 9. .NET Memory Management
- Stack vs. heap
- Managed heap
- Object allocation
- Garbage collection
- GC generations
- Large Object Heap
- Pinned Object Heap
- Garbage collection modes
- Finalization
- IDisposable
- Dispose pattern
- using declarations
- Weak references
- Object pooling
- Memory leaks
- Allocation profiling
- GC performance tuning

Mastery challenge: Diagnose and eliminate excessive allocations in an application.

### 10. High-Performance C#
- Span<T>
- ReadOnlySpan<T>
- Memory<T>
- ReadOnlyMemory<T>
- ref struct
- ref readonly
- scoped
- stackalloc
- ArrayPool
- MemoryPool
- Zero-allocation programming
- SIMD
- Vectorization
- System.Numerics
- Unsafe code
- Pointers
- Fixed buffers
- Native memory
- P/Invoke
- Hardware intrinsics
- BenchmarkDotNet
- Profiling
- Cache locality
- Performance tradeoffs

Microsoft documents spans, stack allocation, memory safety, unsafe code, and native interoperability as advanced C# concepts.

Mastery challenge: Build a high-performance CSV parser using spans and benchmark it against a conventional implementation.

### 11. CLR and Runtime Internals
- Common Language Runtime
- Common Intermediate Language
- Metadata
- Assemblies
- Assembly loading
- AssemblyLoadContext
- JIT compilation
- Tiered compilation
- ReadyToRun
- Native AOT
- Runtime type system
- Method dispatch
- Virtual method tables
- Generic type specialization
- Exception handling internals
- Garbage collector internals
- Runtime diagnostics
- IL inspection
- Disassembly

Mastery challenge: Explain how a virtual method call executes at runtime and inspect its generated machine code.

## LEVEL 5: METAPROGRAMMING AND COMPILER ENGINEERING

### 12. Reflection and Metaprogramming
- Reflection API
- Runtime type inspection
- Custom attributes
- Attribute processing
- Dynamic invocation
- Generic type construction
- Expression trees
- Expression compilation
- Dynamic code generation
- Reflection.Emit
- dynamic keyword
- Dynamic Language Runtime
- Runtime plugin systems
- Dependency injection through reflection
- Serialization metadata
- Trimming compatibility

Mastery challenge: Create a plugin architecture that discovers and loads components dynamically.

### 13. Roslyn and Compiler Development
- Compiler architecture
- Lexical analysis
- Parsing
- Abstract syntax trees
- Syntax trees
- Semantic models
- Symbols
- Compilation API
- Roslyn analyzers
- Code fixes
- Source generators
- Incremental generators
- Custom compiler diagnostics
- Code transformation
- Static code analysis
- Language specification
- Compiler optimizations

Mastery challenge: Develop a Roslyn analyzer that detects a custom coding anti-pattern and provides an automated fix.

## LEVEL 6: SOFTWARE DESIGN AND ARCHITECTURE

### 14. Design Patterns and Principles
- Creational: Singleton, Factory Method, Abstract Factory, Builder, Prototype
- Structural: Adapter, Bridge, Composite, Decorator, Facade, Proxy, Flyweight
- Behavioral: Strategy, Observer, Command, Mediator, State, Template Method, Chain of Responsibility, Visitor
- Advanced architecture: SOLID, DRY, KISS, YAGNI, Dependency inversion, Dependency injection, Inversion of control, Clean Architecture, Hexagonal Architecture, Onion Architecture, Domain-Driven Design, CQRS, Event Sourcing

Mastery challenge: Design an extensible e-commerce system using Clean Architecture and DDD.

## LEVEL 7: ENTERPRISE .NET DEVELOPMENT

### 15. ASP.NET Core Mastery
- HTTP fundamentals
- ASP.NET Core architecture
- Middleware pipeline
- Dependency injection
- Configuration
- Options pattern
- Logging
- Minimal APIs
- Controllers
- Model binding
- Model validation
- Filters
- Authentication
- Authorization
- JWT
- OAuth 2.0
- OpenID Connect
- API versioning
- Rate limiting
- Caching
- Background services
- SignalR
- gRPC
- WebSockets
- API security
- OpenAPI
- Performance optimization

Mastery challenge: Build a secure, scalable REST API with authentication, authorization, caching, and observability.

### 16. Entity Framework Core and Database Engineering
- ORM architecture
- DbContext lifecycle
- Change tracking
- Entity relationships
- Fluent API
- Migrations
- LINQ-to-SQL translation
- Query optimization
- Eager loading, lazy loading, explicit loading
- Transactions
- Optimistic concurrency
- Connection pooling
- Compiled queries
- Raw SQL
- Indexing
- Database normalization
- SQL performance
- Repository pattern tradeoffs
- Unit of Work
- Distributed transactions

Mastery challenge: Build a database-backed order management system with concurrency control.

## LEVEL 8: DISTRIBUTED SYSTEMS AND CLOUD

### 17. Distributed Systems
- Monolith vs. microservices
- Service-oriented architecture
- Distributed communication: REST, gRPC
- Message brokers: RabbitMQ, Kafka
- Event-driven architecture
- Eventual consistency
- Distributed transactions
- Saga pattern
- Outbox pattern
- Idempotency
- Retry policies
- Circuit breakers
- Bulkheads
- Service discovery
- Distributed caching (Redis)
- Distributed tracing
- Fault tolerance
- CAP theorem
- Horizontal scaling

Mastery challenge: Build an event-driven order-processing system using multiple .NET services.

### 18. Cloud-Native .NET and DevOps
- Docker, multi-stage Docker builds, container security
- Kubernetes, Helm
- CI/CD: GitHub Actions, Azure DevOps, automated testing pipelines
- Infrastructure as Code: Terraform
- Azure App Service, Azure Functions, Azure Container Apps, Azure Kubernetes Service, Azure Service Bus, Azure Key Vault
- OpenTelemetry, Prometheus, Grafana, centralized logging
- Health checks
- Blue-green deployments, canary deployments, rollback strategies

Mastery challenge: Deploy a containerized ASP.NET Core microservices application with automated testing, monitoring, and CI/CD.

Note: The learner also knows Python, Docker, pytest, and CI/CD, so this stage should connect those to C# work.

## LEVEL 9: SOFTWARE QUALITY AND SECURITY

### 19. Testing and Security Engineering
- Testing: unit testing (xUnit, NUnit, MSTest), mocking, test doubles, integration testing, end-to-end testing, contract testing, property-based testing, mutation testing, load testing, stress testing, benchmark testing, Testcontainers, TDD, BDD
- Security: secure coding principles, OWASP Top 10, SQL injection prevention, cross-site scripting prevention, CSRF protection, authentication security, authorization policies, cryptography fundamentals, encryption and hashing, secrets management, certificate management, secure API design, threat modeling, supply-chain security

Mastery challenge: Build a secure API with comprehensive automated security and integration tests.

## LEVEL 10: EXPERT AND ARCHITECT-LEVEL MASTERY

### 20. Advanced Engineering and System Design
- Large-scale system architecture, high-throughput processing, low-latency programming
- Lock-free programming, concurrent data structures, memory models
- Performance engineering, profiling production applications
- Distributed consistency, fault-tolerant architecture, resilience engineering, capacity planning
- Database sharding, event-driven architecture at scale
- System observability, runtime debugging, production incident analysis
- Technical decision records, architecture tradeoff analysis
- Library and framework design, public API design, backward compatibility, versioning strategies
- Technical leadership

Mastery challenge: Design, implement, benchmark, deploy, and operate a production-grade distributed system.

## Recommended learning order (site navigation)

| Phase | Topics | Target competency |
|---|---|---|
| 1 | C# fundamentals and OOP | Strong language foundation |
| 2 | Generics, collections, LINQ | Advanced application programming |
| 3 | Delegates and functional programming | Flexible application design |
| 4 | Multithreading and async/await | Concurrent programming |
| 5 | Memory management and CLR | Runtime understanding |
| 6 | High-performance C# | Performance optimization |
| 7 | Reflection and Roslyn | Metaprogramming |
| 8 | Design patterns and architecture | Software design |
| 9 | ASP.NET Core and EF Core | Enterprise application development |
| 10 | Distributed systems | Scalable architectures |
| 11 | Cloud, Docker, and CI/CD | Production deployment |
| 12 | Testing, security, and system design | Expert engineering |

The site should show this as the suggested progression, not a fixed schedule.

## 10 Projects to Prove C# Mastery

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

For each project, the site should cover: correctness (automated tests), performance (benchmarks), maintainability (architecture and docs), security (threat modeling and safeguards), and production readiness (logging, monitoring, deployment, recovery).

## Official Microsoft references (link from the site)
- C# Programming Guide: https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/
- C# Programming Concepts
- C# Language Reference: https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/
- C# Language Specification: https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/
- ASP.NET Core: https://learn.microsoft.com/en-us/aspnet/core/
- EF Core: https://learn.microsoft.com/en-us/ef/core/

## Priority areas (show on the home page)
1. C# language internals: type system, generics, delegates, LINQ, expression trees.
2. Concurrency: threads, tasks, async/await, synchronization, cancellation.
3. Runtime and performance: CLR, garbage collection, memory management, profiling.
4. Architecture: SOLID, design patterns, Clean Architecture, distributed systems.
5. Production engineering: ASP.NET Core, databases, testing, security, Docker, CI/CD.

Core message for the home page: knowing C# syntax makes you a programmer; understanding its runtime, tradeoffs, and architectural applications makes you an expert.
