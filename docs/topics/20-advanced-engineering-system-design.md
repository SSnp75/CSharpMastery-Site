# Advanced Engineering and System Design

## Concept
Expert engineering means making decisions about systems that are too large for one person to hold in mind. A large system splits into parts that run on many machines, and each part has a throughput target, a latency budget, and a failure mode. Good design starts from measured requirements. It states the load, the acceptable latency, the data volume, and the recovery time, then chooses the simplest structure that meets them.

Performance work in .NET depends on measurement. The runtime already handles most allocation and scheduling, so an expert first finds the bottleneck with a profiler, an event listener, or a benchmark, then changes one thing and measures again. Lock-free code, custom memory layouts, and hand-tuned pipelines carry a high maintenance cost, so use them only when measurement shows that simpler code cannot meet the target. Memory models explain why a fast path can still be wrong without the correct atomic operations.

Distributed systems fail partially. A network call can succeed on the server and time out on the client, a replica can hold stale data, and a retry can repeat a side effect. Design for these cases with timeouts, bounded retries, idempotent operations, quorum rules, and sharding keys that spread load evenly. Observability, with metrics, traces, and structured logs, tells you which of these failures is happening in production.

Architecture also includes the people and records around the code. Technical decision records capture why a choice was made. Public APIs and libraries need versioning and backward compatibility, because consumers you do not control depend on them. Technical leadership turns those practices into ownership, review, and follow-up on each action that a decision creates.

## Syntax
```text
# ADR-<number>: <decision-title>

Status: <proposed | accepted | superseded>

## Context
<forces that shaped the decision>

## Decision
<the choice and its scope>
```
This grammar shows the structure of a technical decision record, which the Technical decision records use case generates in C#. The number grows in order and never gets reused. A record with the status `superseded` names the newer record that replaces it. Each record states the context before the decision, so a reader can judge whether the decision still applies. Keep one decision in each record.

## Use cases

### Large-scale system architecture
A large system routes each request to a cell, which is a self-contained group of services for one region or tenant group. The router below sends a request to the regional cell and falls back to a global cell when no regional cell exists. This keeps a failure inside one cell from spreading to the others. The example uses a dictionary with ordinal string comparison, so region names match exactly.

```csharp
var regions = new Dictionary<string, string>(StringComparer.Ordinal)
{
    ["eu-west"] = "orders-eu.internal",
    ["us-east"] = "orders-us.internal",
};

string[] requests = { "us-east", "eu-west", "ap-south" };

foreach (string region in requests)
{
    string target = regions.TryGetValue(region, out string? host)
        ? host
        : "orders-global.internal";

    Console.WriteLine($"{region} -> {target}");
}
```

**Expected output**

```text
us-east -> orders-us.internal
eu-west -> orders-eu.internal
ap-south -> orders-global.internal
```

### High-throughput processing
High-throughput processing overlaps reading, processing, and writing, and it bounds the queue between the stages so memory stays flat. This example uses a bounded `Channel<T>` with 1,024 slots. One producer writes 100,000 items, and four consumers read them with `ReadAllAsync`. The `Interlocked` operations keep the shared totals correct when consumers run in parallel. The `Channel` types come from `System.Threading.Channels`, which is part of the shared framework.

```csharp
using System.Threading.Channels;

const int ItemCount = 100_000;

var channel = Channel.CreateBounded<int>(new BoundedChannelOptions(1024)
{
    FullMode = BoundedChannelFullMode.Wait,
    SingleWriter = true,
});

long total = 0;
int processed = 0;

Task producer = Task.Run(async () =>
{
    for (int i = 1; i <= ItemCount; i++)
    {
        await channel.Writer.WriteAsync(i);
    }

    channel.Writer.Complete();
});

Task[] consumers = Enumerable.Range(0, 4).Select(_ => Task.Run(async () =>
{
    await foreach (int item in channel.Reader.ReadAllAsync())
    {
        Interlocked.Add(ref total, item);
        Interlocked.Increment(ref processed);
    }
})).ToArray();

await producer;
await Task.WhenAll(consumers);

Console.WriteLine($"Processed: {processed}");
Console.WriteLine($"Checksum: {total}");
```

**Expected output**

```text
Processed: 100000
Checksum: 5000050000
```

### Low-latency programming
Low-latency code avoids work that the garbage collector or the runtime must do on the hot path. Boxing, hidden allocations, and virtual calls add time to every call. This example sums spans with a generic method constrained to `INumber<T>`, so the same code runs on `int` without boxing. The method reads from a `ReadOnlySpan<T>`, so callers can pass a slice of an array without copying it. Generic math with `INumber<T>` needs C# 11 (.NET 7) or later.

```csharp
using System.Numerics;

static T SumAll<T>(ReadOnlySpan<T> values) where T : INumber<T>
{
    T total = T.Zero;
    foreach (T value in values)
    {
        total += value;
    }

    return total;
}

int[] prices = Enumerable.Range(1, 1000).ToArray();

Console.WriteLine($"Sum of all values: {SumAll<int>(prices)}");
Console.WriteLine($"Sum of first ten values: {SumAll<int>(prices.AsSpan(0, 10))}");
```

**Expected output**

```text
Sum of all values: 500500
Sum of first ten values: 55
```

### Lock-free programming
Lock-free code uses atomic operations instead of a lock, so a thread that stalls never blocks the others from making progress. This example keeps the highest sample value with a compare-and-swap loop. `Interlocked.CompareExchange` replaces the stored value only when it still equals the value the loop read. A retry happens only when another thread changed the value in between.

```csharp
int highest = 0;
int[] samples = { 5, 42, 17, 99, 3, 64 };

Task[] tasks = samples.Select(sample => Task.Run(() =>
{
    int current;
    do
    {
        current = Volatile.Read(ref highest);
        if (sample <= current)
        {
            return;
        }
    }
    while (Interlocked.CompareExchange(ref highest, sample, current) != current);
})).ToArray();

await Task.WhenAll(tasks);

Console.WriteLine($"Highest sample: {highest}");
```

**Expected output**

```text
Highest sample: 99
```

### Concurrent data structures
A concurrent data structure is safe for simultaneous readers and writers. `ConcurrentDictionary<TKey, TValue>` provides atomic update operations, so `AddOrUpdate` increments a count without an external lock. Four tasks each record 3,000 words, and the totals stay exact because every update is atomic. The output sorts the words with ordinal comparison, so the order does not depend on thread timing.

```csharp
using System.Collections.Concurrent;

var counts = new ConcurrentDictionary<string, int>();
string[] words = { "red", "green", "blue" };

Task[] tasks = Enumerable.Range(0, 4).Select(_ => Task.Run(() =>
{
    for (int i = 0; i < 3000; i++)
    {
        string word = words[i % words.Length];
        counts.AddOrUpdate(word, 1, (_, current) => current + 1);
    }
})).ToArray();

await Task.WhenAll(tasks);

foreach (string word in words.OrderBy(w => w, StringComparer.Ordinal))
{
    Console.WriteLine($"{word}: {counts[word]}");
}
```

**Expected output**

```text
blue: 4000
green: 4000
red: 4000
```

### Memory models
A memory model defines the order in which one thread's writes become visible to another thread. Without a barrier, the reader can see a flag set to `true` before it sees the data written before that flag. `Volatile.Write` publishes the data with release semantics, and `Volatile.Read` reads the flag with acquire semantics. Together they guarantee that the reader sees the payload once it sees the flag.

```csharp
int payload = 0;
bool ready = false;

Task writer = Task.Run(() =>
{
    payload = 42;
    Volatile.Write(ref ready, true);
});

Task<int> reader = Task.Run(() =>
{
    while (!Volatile.Read(ref ready))
    {
        Thread.SpinWait(10);
    }

    return payload;
});

await writer;
int observed = await reader;

Console.WriteLine($"Reader observed payload: {observed}");
```

**Expected output**

```text
Reader observed payload: 42
```

### Performance engineering
Performance engineering compares a change against a measured baseline and keeps the change only when the result is both faster and correct. This example checks correctness first. It computes the same result with LINQ and with a plain loop, then confirms that the results match before any timing is compared. For timing, use BenchmarkDotNet, which runs warm-up iterations and reports allocations. Timing printed by a single run is too noisy to decide anything.

```csharp
int[] values = Enumerable.Range(1, 1_000_000).ToArray();

long viaLinq = values.Where(v => v % 3 == 0).Sum(v => (long)v);

long viaLoop = 0;
foreach (int v in values)
{
    if (v % 3 == 0)
    {
        viaLoop += v;
    }
}

Console.WriteLine($"LINQ result: {viaLinq}");
Console.WriteLine($"Loop result: {viaLoop}");
Console.WriteLine($"Results match: {viaLinq == viaLoop}");
```

**Expected output**

```text
LINQ result: 166666833333
Loop result: 166666833333
Results match: True
```

### Profiling production applications
Production profiling must not stop the service, so it uses low-overhead sources such as runtime counters. The `System.Runtime` event source publishes counters for GC, JIT, thread pool, and exceptions. This example attaches an `EventListener` to that source in process and waits for the first counter event. The command-line tools `dotnet-counters` and `dotnet-trace` read the same source from outside the process. The `WaitAsync` method with a timeout stops the example from waiting forever.

```csharp
using System.Diagnostics.Tracing;

using var listener = new RuntimeCounterListener();
string source = await listener.FirstCounterSource.Task.WaitAsync(TimeSpan.FromSeconds(10));

Console.WriteLine($"First runtime counter event came from: {source}");

sealed class RuntimeCounterListener : EventListener
{
    public TaskCompletionSource<string> FirstCounterSource { get; } =
        new(TaskCreationOptions.RunContinuationsAsynchronously);

    protected override void OnEventSourceCreated(EventSource eventSource)
    {
        if (eventSource.Name == "System.Runtime")
        {
            EnableEvents(
                eventSource,
                EventLevel.Informational,
                EventKeywords.All,
                new Dictionary<string, string?> { ["EventCounterIntervalSec"] = "1" });
        }
    }

    protected override void OnEventWritten(EventWrittenEventArgs eventData)
    {
        if (eventData.EventName == "EventCounters")
        {
            FirstCounterSource.TrySetResult(eventData.EventSource.Name);
        }
    }
}
```

**Expected output**

```text
First runtime counter event came from: System.Runtime
```

### Distributed consistency
In a replicated store, a write goes to `W` replicas and a read asks `R` replicas. When `W + R` is greater than the replica count `N`, every read quorum shares at least one replica with every write quorum, so a read sees the latest acknowledged write. When the sum is not greater, a read can return stale data. This example checks the rule for three configurations. It is arithmetic, so it runs instantly.

```csharp
static bool QuorumsOverlap(int replicas, int writeQuorum, int readQuorum)
{
    return writeQuorum + readQuorum > replicas;
}

Console.WriteLine($"N=3 W=2 R=2 overlap: {QuorumsOverlap(3, 2, 2)}");
Console.WriteLine($"N=3 W=1 R=1 overlap: {QuorumsOverlap(3, 1, 1)}");
Console.WriteLine($"N=5 W=3 R=3 overlap: {QuorumsOverlap(5, 3, 3)}");
```

**Expected output**

```text
N=3 W=2 R=2 overlap: True
N=3 W=1 R=1 overlap: False
N=5 W=3 R=3 overlap: True
```

### Fault-tolerant architecture
A fault-tolerant read tries the next replica when one fails, and it stops after a fixed number of attempts. This example simulates a primary that does not answer and two replicas. The loop records every attempt, so the output shows the failover order. The local function stands in for a network call, and the `primary` entry plays the role of a node that is down.

```csharp
var attempts = new List<string>();

string? ReadFrom(string replica)
{
    attempts.Add(replica);
    return replica == "primary" ? null : $"value from {replica}";
}

string[] replicas = { "primary", "replica-1", "replica-2" };
string? value = null;

foreach (string replica in replicas)
{
    value = ReadFrom(replica);
    if (value is not null)
    {
        break;
    }
}

Console.WriteLine($"Attempts: {string.Join(" -> ", attempts)}");
Console.WriteLine($"Result: {value}");
```

**Expected output**

```text
Attempts: primary -> replica-1
Result: value from replica-1
```

### Resilience engineering
Resilience engineering limits how a failure spreads. Polly 8 builds a resilience pipeline from strategies such as retry, timeout, and circuit breaker. This example adds a retry strategy that catches `TimeoutException`, retries up to three times with no delay, and runs an operation that fails twice before it succeeds. Real retries use a backoff delay and only retry operations that are safe to repeat.

Requires NuGet package `Polly` version 8.6.5.
```csharp
using Polly;
using Polly.Retry;

int calls = 0;

ResiliencePipeline pipeline = new ResiliencePipelineBuilder()
    .AddRetry(new RetryStrategyOptions
    {
        MaxRetryAttempts = 3,
        Delay = TimeSpan.Zero,
        ShouldHandle = new PredicateBuilder().Handle<TimeoutException>(),
    })
    .Build();

string result = pipeline.Execute(_ =>
{
    calls++;
    if (calls < 3)
    {
        throw new TimeoutException("simulated timeout");
    }

    return $"succeeded on call {calls}";
});

Console.WriteLine($"Calls made: {calls}");
Console.WriteLine($"Result: {result}");
```

**Expected output**

```text
Calls made: 3
Result: succeeded on call 3
```

### Capacity planning
Capacity planning starts from the arrival rate and the time each request spends in the system. Little's law states that the average number of requests in the system equals the arrival rate times the average time each request spends there. This example turns 500 requests per second at 200 ms average latency into 100 concurrent requests, adds 30% headroom, and divides by the concurrency each instance supports. The integer arithmetic rounds the instance count up.

```csharp
int requestsPerSecond = 500;
int averageLatencyMs = 200;
int headroomPercent = 30;
int concurrencyPerInstance = 25;

// Little's law: concurrent requests = arrival rate * time in system.
int concurrentRequests = requestsPerSecond * averageLatencyMs / 1000;
int withHeadroom = concurrentRequests * (100 + headroomPercent) / 100;
int instances = (withHeadroom + concurrencyPerInstance - 1) / concurrencyPerInstance;

Console.WriteLine($"Concurrent requests at steady state: {concurrentRequests}");
Console.WriteLine($"Concurrency with {headroomPercent}% headroom: {withHeadroom}");
Console.WriteLine($"Instances at {concurrencyPerInstance} concurrent requests each: {instances}");
```

**Expected output**

```text
Concurrent requests at steady state: 100
Concurrency with 30% headroom: 130
Instances at 25 concurrent requests each: 6
```

### Database sharding
Sharding splits one dataset across several databases by a shard key. The shard function must give the same answer in every process and on every restart. `string.GetHashCode` is randomized per process in .NET, so it cannot pick a shard. This example uses FNV-1a, a simple hash with a fixed result, to map each customer ID to one of four shards.

```csharp
static int ShardFor(string customerId, int shardCount)
{
    uint hash = 2166136261;
    foreach (char c in customerId)
    {
        hash ^= c;
        hash *= 16777619;
    }

    return (int)(hash % (uint)shardCount);
}

string[] customers = { "cust-1001", "cust-1002", "cust-1003", "cust-2001" };

foreach (string customer in customers)
{
    Console.WriteLine($"{customer} -> shard {ShardFor(customer, 4)}");
}
```

**Expected output**

```text
cust-1001 -> shard 3
cust-1002 -> shard 2
cust-1003 -> shard 1
cust-2001 -> shard 0
```

### Event-driven architecture at scale
At scale, events go to partitions, and each partition has one consumer. Events that share a key stay in one partition, so the consumer sees them in order. This example routes events for three order keys across four partitions with a stable key hash. Each consumer keeps its own results, and the merge step runs after every consumer finishes, so no shared state needs a lock. The output lists each key with its events in sequence.

```csharp
using System.Threading.Channels;

const int PartitionCount = 4;
string[] keys = { "order-A", "order-B", "order-C" };

var partitions = Enumerable.Range(0, PartitionCount)
    .Select(_ => Channel.CreateUnbounded<(string Key, int Sequence)>())
    .ToArray();

Task<Dictionary<string, List<int>>>[] consumers = partitions.Select(channel => Task.Run(async () =>
{
    var seen = new Dictionary<string, List<int>>();
    await foreach ((string key, int sequence) in channel.Reader.ReadAllAsync())
    {
        if (!seen.TryGetValue(key, out List<int>? list))
        {
            list = new List<int>();
            seen[key] = list;
        }

        list.Add(sequence);
    }

    return seen;
})).ToArray();

for (int sequence = 1; sequence <= 3; sequence++)
{
    foreach (string key in keys)
    {
        int partition = key.Sum(c => (int)c) % PartitionCount;
        partitions[partition].Writer.TryWrite((key, sequence));
    }
}

foreach (Channel<(string Key, int Sequence)> channel in partitions)
{
    channel.Writer.Complete();
}

Dictionary<string, List<int>>[] results = await Task.WhenAll(consumers);

var merged = new SortedDictionary<string, List<int>>(StringComparer.Ordinal);
foreach (Dictionary<string, List<int>> seen in results)
{
    foreach (KeyValuePair<string, List<int>> entry in seen)
    {
        merged[entry.Key] = entry.Value;
    }
}

foreach (KeyValuePair<string, List<int>> entry in merged)
{
    Console.WriteLine($"{entry.Key}: {string.Join(",", entry.Value)}");
}
```

**Expected output**

```text
order-A: 1,2,3
order-B: 1,2,3
order-C: 1,2,3
```

### System observability
Observability records what the system does, in three forms: metrics for counts and rates, traces for the path of one request, and logs for discrete events. .NET exposes metrics through `System.Diagnostics.Metrics.Meter` and traces through `ActivitySource`. This example records a counter and two spans, then reads both back with `MeterListener` and `ActivityListener`. OpenTelemetry exporters forward the same data to Prometheus, Jaeger, or another backend (covered in topic 18).

```csharp
using System.Diagnostics;
using System.Diagnostics.Metrics;

var spanNames = new List<string>();
long orderTotal = 0;

using var meter = new Meter("Orders.Service", "1.0.0");
Counter<int> processed = meter.CreateCounter<int>("orders.processed");

using var meterListener = new MeterListener();
meterListener.InstrumentPublished = (instrument, listener) =>
{
    if (instrument.Meter.Name == "Orders.Service")
    {
        listener.EnableMeasurementEvents(instrument);
    }
};
meterListener.SetMeasurementEventCallback<int>((instrument, measurement, tags, state) => orderTotal += measurement);
meterListener.Start();

using var source = new ActivitySource("Orders.Service", "1.0.0");
using var activityListener = new ActivityListener
{
    ShouldListenTo = activitySource => activitySource.Name == "Orders.Service",
    Sample = (ref ActivityCreationOptions<ActivityContext> options) => ActivitySamplingResult.AllData,
    ActivityStopped = activity => spanNames.Add(activity.OperationName),
};
ActivitySource.AddActivityListener(activityListener);

using (Activity? first = source.StartActivity("ProcessOrder"))
{
    processed.Add(2);
}

using (Activity? second = source.StartActivity("ChargePayment"))
{
    processed.Add(3);
}

Console.WriteLine($"Counter total: {orderTotal}");
Console.WriteLine($"Spans: {string.Join(", ", spanNames)}");
```

**Expected output**

```text
Counter total: 5
Spans: ProcessOrder, ChargePayment
```

### Runtime debugging
Runtime debugging starts with the exception itself. The exception type, the method that threw it, and the message identify most faults before you open a debugger. `TargetSite` returns the method where the exception was thrown. `NoInlining` keeps the JIT compiler from inlining `Divide` into its caller, so the throwing method keeps its own name in the output. The method is a static method of a named class, because a local function reports a compiler-generated name.

```csharp
using System.Runtime.CompilerServices;

try
{
    Calculator.Divide(10, 0);
}
catch (DivideByZeroException ex)
{
    Console.WriteLine($"Exception type: {ex.GetType().Name}");
    Console.WriteLine($"Thrown in: {ex.TargetSite?.Name}");
    Console.WriteLine($"Message: {ex.Message}");
}

public static class Calculator
{
    [MethodImpl(MethodImplOptions.NoInlining)]
    public static int Divide(int numerator, int denominator)
    {
        return numerator / denominator;
    }
}
```

**Expected output**

```text
Exception type: DivideByZeroException
Thrown in: Divide
Message: Attempted to divide by zero.
```

### Production incident analysis
Incident analysis reads logs in time order and answers three questions: when did errors start, which error dominates, and which minute was worst. This example parses four log lines with a fixed format, filters the errors, groups them by minute and message, and prints the results. The minute is the first 16 characters of the ISO 8601 timestamp, so grouping by it needs no date parsing. The range operator on strings needs C# 8 or later.

```csharp
string[] logLines =
{
    "2025-06-01T10:00:05Z INFO checkout ok",
    "2025-06-01T10:01:12Z ERROR payment timeout",
    "2025-06-01T10:01:40Z ERROR payment timeout",
    "2025-06-01T10:02:03Z INFO checkout ok",
    "2025-06-01T10:05:30Z ERROR database deadlock",
};

string[][] errors = logLines
    .Select(line => line.Split(' ', 3))
    .Where(parts => parts[1] == "ERROR")
    .ToArray();

Console.WriteLine($"Error count: {errors.Length}");
Console.WriteLine($"First error: {string.Join(' ', errors[0])}");

var busiest = errors
    .GroupBy(parts => parts[0][..16])
    .MaxBy(group => group.Count())!;

Console.WriteLine($"Busiest minute: {busiest.Key} ({busiest.Count()} errors)");

foreach (var group in errors.GroupBy(parts => parts[2]).OrderBy(g => g.Key, StringComparer.Ordinal))
{
    Console.WriteLine($"{group.Key}: {group.Count()}");
}
```

**Expected output**

```text
Error count: 3
First error: 2025-06-01T10:01:12Z ERROR payment timeout
Busiest minute: 2025-06-01T10:01 (2 errors)
database deadlock: 1
payment timeout: 2
```

### Technical decision records
A technical decision record (ADR) states the context, the decision, and its consequences, so a future engineer can see why the system works as it does. Generating the record from data keeps numbering and layout consistent. This example stores one decision as a record and renders it with a raw string literal, which keeps the Markdown layout readable in source code. Raw string literals need C# 11 (.NET 7) or later.

```csharp
var adr = new DecisionRecord(
    Number: 7,
    Title: "Use a bounded channel between the parser and the writer",
    Status: "Accepted",
    Context: "The parser can produce data faster than the writer can store it.",
    Decision: "Use a bounded channel with 1024 slots and wait when it is full.",
    Consequences: "Memory stays flat under load. Producers slow down when the writer lags.");

Console.WriteLine(adr.ToMarkdown());

public sealed record DecisionRecord(
    int Number,
    string Title,
    string Status,
    string Context,
    string Decision,
    string Consequences)
{
    public string ToMarkdown() => $"""
        # ADR-{Number:D4}: {Title}

        Status: {Status}

        ## Context
        {Context}

        ## Decision
        {Decision}

        ## Consequences
        {Consequences}
        """;
}
```

**Expected output**

```text
# ADR-0007: Use a bounded channel between the parser and the writer

Status: Accepted

## Context
The parser can produce data faster than the writer can store it.

## Decision
Use a bounded channel with 1024 slots and wait when it is full.

## Consequences
Memory stays flat under load. Producers slow down when the writer lags.
```

### Architecture tradeoff analysis
Architecture tradeoff analysis compares options on weighted criteria, so the team can see which factors drive the result. Each option gets a score per criterion, and the weighted sum ranks the options. The weights should come from the requirements before the scores are filled in, because weights chosen after the scores tend to favor the preferred option. This example compares a modular monolith with microservices on latency, operational effort, and team familiarity.

```csharp
var criteria = new (string Name, int Weight)[]
{
    ("Latency", 5),
    ("Operational effort", 3),
    ("Team familiarity", 2),
};

var options = new (string Name, int[] Scores)[]
{
    ("Modular monolith", new[] { 3, 5, 5 }),
    ("Microservices", new[] { 4, 2, 2 }),
};

int Total(int[] scores)
{
    int total = 0;
    for (int i = 0; i < criteria.Length; i++)
    {
        total += criteria[i].Weight * scores[i];
    }

    return total;
}

foreach (var option in options)
{
    Console.WriteLine($"{option.Name}: {Total(option.Scores)}");
}

var best = options.MaxBy(option => Total(option.Scores));
Console.WriteLine($"Highest weighted score: {best.Name}");
```

**Expected output**

```text
Modular monolith: 40
Microservices: 30
Highest weighted score: Modular monolith
```

### Library and framework design
A library exposes a small surface and makes invalid states unrepresentable. Required members force callers to supply mandatory values, default values cover the common case, and immutable records let callers copy a configuration with `with` without changing the original. This example defines a client options record and shows the copy. The `required` modifier needs C# 11 (.NET 7) or later.

```csharp
var options = new ClientOptions
{
    BaseAddress = new Uri("https://api.example.com/"),
};

Console.WriteLine($"Base: {options.BaseAddress}");
Console.WriteLine($"Timeout seconds: {options.Timeout.TotalSeconds}");
Console.WriteLine($"Retries: {options.MaxRetries}");

ClientOptions custom = options with { MaxRetries = 5 };
Console.WriteLine($"Copy with retries: {custom.MaxRetries}, original: {options.MaxRetries}");

public sealed record ClientOptions
{
    public required Uri BaseAddress { get; init; }

    public TimeSpan Timeout { get; init; } = TimeSpan.FromSeconds(30);

    public int MaxRetries { get; init; } = 3;
}
```

**Expected output**

```text
Base: https://api.example.com/
Timeout seconds: 30
Retries: 3
Copy with retries: 5, original: 3
```

### Public API design
A public API is hard to change after release, so its types should state their rules. A strongly typed identifier prevents passing a customer ID where an order ID belongs. The `TryParse` method returns a Boolean and an `out` value, so callers can handle bad input without catching exceptions. The constructor rejects values that the domain does not allow.

```csharp
using System.Globalization;

Console.WriteLine(OrderId.TryParse("42", out OrderId parsed) ? $"Parsed {parsed.Value}" : "Rejected");
Console.WriteLine(OrderId.TryParse("abc", out _) ? "Parsed" : "Rejected");

public readonly record struct OrderId
{
    public OrderId(int value)
    {
        if (value <= 0)
        {
            throw new ArgumentOutOfRangeException(nameof(value), "Order IDs start at 1.");
        }

        Value = value;
    }

    public int Value { get; }

    public static bool TryParse(string? text, out OrderId id)
    {
        if (int.TryParse(text, NumberStyles.None, CultureInfo.InvariantCulture, out int value) && value > 0)
        {
            id = new OrderId(value);
            return true;
        }

        id = default;
        return false;
    }
}
```

**Expected output**

```text
Parsed 42
Rejected
```

### Backward compatibility
Backward compatibility lets an old reader accept new data. `System.Text.Json` ignores unknown properties by default, and it leaves a property at its initializer value when the payload omits it. A v2 type that adds a property with a default value can therefore read v1 payloads, and a v1 reader can ignore the v2 fields it does not know. This example deserializes one v1 payload and one v2 payload with the same type.

```csharp
using System.Text.Json;

string v1 = """{"Id":7,"Status":"Shipped"}""";
string v2 = """{"Id":8,"Status":"Pending","Currency":"EUR","Channel":"web"}""";

OrderV2 fromV1 = JsonSerializer.Deserialize<OrderV2>(v1)!;
OrderV2 fromV2 = JsonSerializer.Deserialize<OrderV2>(v2)!;

Console.WriteLine($"From v1 payload: Id={fromV1.Id}, Status={fromV1.Status}, Currency={fromV1.Currency}");
Console.WriteLine($"From v2 payload with extra field: Id={fromV2.Id}, Status={fromV2.Status}, Currency={fromV2.Currency}");

public sealed class OrderV2
{
    public int Id { get; init; }

    public string Status { get; init; } = "Pending";

    // Added in v2. Payloads from v1 leave this at its default.
    public string Currency { get; init; } = "USD";
}
```

**Expected output**

```text
From v1 payload: Id=7, Status=Shipped, Currency=USD
From v2 payload with extra field: Id=8, Status=Pending, Currency=EUR
```

### Versioning strategies
A versioning strategy states which client versions a server accepts. With semantic versioning, a change that breaks callers raises the major version, and an additive change raises the minor version. A server with minor version 4 can serve any client on the same major version with a minor version up to 4. This example applies that rule to a list of client versions.

```csharp
static bool IsCompatible(Version client, Version server)
{
    return client.Major == server.Major && server.Minor >= client.Minor;
}

var server = new Version(2, 4, 0);

foreach (string text in new[] { "2.1.0", "2.4.0", "2.5.0", "3.0.0" })
{
    Version client = Version.Parse(text);
    string verdict = IsCompatible(client, server) ? "compatible" : "incompatible";
    Console.WriteLine($"Client {client} with server {server}: {verdict}");
}
```

**Expected output**

```text
Client 2.1.0 with server 2.4.0: compatible
Client 2.4.0 with server 2.4.0: compatible
Client 2.5.0 with server 2.4.0: incompatible
Client 3.0.0 with server 2.4.0: incompatible
```

### Technical leadership
Technical leadership turns decisions into owned work. Every action from a design review needs one owner and a due date, and the owner's list shows what each person must deliver next. This example groups review actions by owner and sorts each list by due date. The output uses invariant date formatting, so it reads the same on any machine.

```csharp
using System.Globalization;

var actions = new[]
{
    new ActionItem("Write the ADR for the message broker", "Dana", new DateOnly(2025, 7, 1)),
    new ActionItem("Add a load test to the release pipeline", "Lee", new DateOnly(2025, 7, 8)),
    new ActionItem("Review the on-call runbook for the payments service", "Dana", new DateOnly(2025, 7, 15)),
};

foreach (var owner in actions.GroupBy(a => a.Owner).OrderBy(g => g.Key, StringComparer.Ordinal))
{
    Console.WriteLine($"{owner.Key}:");
    foreach (ActionItem item in owner.OrderBy(a => a.DueDate))
    {
        Console.WriteLine($"  {item.DueDate.ToString("yyyy-MM-dd", CultureInfo.InvariantCulture)} {item.Title}");
    }
}

public sealed record ActionItem(string Title, string Owner, DateOnly DueDate);
```

**Expected output**

```text
Dana:
  2025-07-01 Write the ADR for the message broker
  2025-07-15 Review the on-call runbook for the payments service
Lee:
  2025-07-08 Add a load test to the release pipeline
```

## Common pitfalls
- Optimizing before measuring. A change that removes an allocation from a path that takes 0.1% of the time gives no visible gain. Profile first, change one thing, and compare the same benchmark before and after.
- Using an unbounded channel between stages. A fast producer fills memory when the consumer falls behind, and the process fails late under load. Use a bounded channel with `BoundedChannelFullMode.Wait` so the producer slows down.
- Writing lock-free code without the right memory ordering. The reader sees a flag before the data, and the bug appears only on some processors. Use `Volatile`, `Interlocked`, or a lock, and test the publication path under load.
- Using `string.GetHashCode` to choose a shard. The shard for a key changes on every process restart, so data becomes unreachable. Use a stable hash such as FNV-1a or a hash from a library with a fixed algorithm.
- Retrying a non-idempotent operation. A retry after a timeout can charge a customer twice when the first attempt succeeded. Send an idempotency key with each request and let the server ignore the duplicate.
- Retrying without a backoff delay. Every client retries at once, and the overloaded service receives more traffic than before. Use exponential backoff with jitter and a retry limit.
- Assuming a quorum read is always fresh. A read with `R + W` not greater than `N` can return the old value. Choose quorum sizes that overlap, or accept and document stale reads.
- Profiling a Debug build. The Debug build changes inlining and optimization, so the profile points to the wrong method. Measure a Release build on a machine that matches production.
- Changing a public type in a minor release. Existing callers fail to compile or fail at run time. Add new members as optional, deprecate old members with `[Obsolete]`, and remove them only in a major release.
- Writing a decision record after the work is finished. The record reconstructs the decision from memory and misses the rejected options. Write the record while the team is still choosing, and link it from the code it governs.
- Choosing an architecture by fashion. A microservice split adds network calls, deployments, and failure modes that a small team may not be able to run. Score the options on the criteria your requirements name, and record the weights before the scores.
- Adding a required field to a shared contract without a version. Old consumers reject every message. Add the field as optional with a default, and publish the new version before any producer depends on it.

## Mastery challenge
Design, implement, benchmark, deploy, and operate a production-grade distributed system.
