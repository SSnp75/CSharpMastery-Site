# Async/Await Internals

## Concept

Asynchronous code starts an operation, such as a file read or a timer, and frees the calling thread until the operation completes. In .NET, the unit of asynchronous work is `Task` when the operation has no result and `Task<T>` when it has one. `ValueTask<T>` is a struct that avoids allocating a `Task` when the result is already available. The older Asynchronous Programming Model (APM) uses `BeginX` and `EndX` method pairs, and the Event-based Asynchronous Pattern (EAP) uses events. The task-based asynchronous pattern (TAP) built on `Task` replaces both.

An asynchronous method is marked `async` and returns one of the awaitable types. The compiler rewrites the method into a state machine type that stores the method's locals and the point of the next `await`. When an awaited operation is still running, the method returns to its caller. When the operation completes, the runtime calls the state machine, which resumes after the `await`. An exception thrown inside the method is stored on the returned task and rethrown at the `await`.

Several runtime objects decide where and with what context a continuation runs. A `SynchronizationContext`, when one is present, receives continuations, which is how UI applications return to the UI thread. A `TaskScheduler` runs tasks, and the default scheduler uses the thread pool. An `ExecutionContext` carries values such as `AsyncLocal<T>` across awaits. `ConfigureAwait(false)` tells an `await` to skip the captured `SynchronizationContext`.

Cancellation uses a `CancellationToken` that the caller passes down the call chain. Channels and async streams move data between producers and consumers, and backpressure limits how much data waits in a queue. Structured concurrency keeps child tasks inside a scope that finishes only after every child finishes.

## Syntax

```text
<access-modifier> async <return-type> <method-name>(<parameter-list>)
{
    await <awaitable-expression>;
    return <value>;
}
await foreach (<type> <item> in <async-enumerable-expression>) <statement-block>
await using (<disposable-expression>) <statement-block>
```

An `async` method returns `void`, `Task`, `Task<T>`, `ValueTask`, `ValueTask<T>`, or `IAsyncEnumerable<T>`. The `await` operator accepts an awaitable expression, usually a `Task` or a `ValueTask`. Use `async void` only for event handlers, because the caller cannot observe its exceptions. An `async` iterator uses `yield return` and returns `IAsyncEnumerable<T>`. The `await foreach` and `await using` forms consume async streams and release async resources.

## Use cases

### Asynchronous programming models

The Event-based Asynchronous Pattern exposes a callback through an event, and the Task-based asynchronous pattern exposes a `Task` that completes when the work finishes. `TaskCompletionSource<T>` connects the two models. This example wraps a `Downloader` that raises an event and returns a `Task<string>` to its caller.

```csharp
var downloader = new Downloader();
string content = await DownloadAsync(downloader, "file-a");
Console.WriteLine(content);

Task<string> DownloadAsync(Downloader source, string name)
{
    var completion = new TaskCompletionSource<string>();
    source.Completed += (sender, data) => completion.SetResult(data);
    source.Start(name);
    return completion.Task;
}

class Downloader
{
    public event EventHandler<string>? Completed;

    public void Start(string name)
    {
        Completed?.Invoke(this, $"data from {name}");
    }
}
```

**Expected output**

```text
data from file-a
```

### `Task`

A `Task` represents an asynchronous operation that produces no value. An `async` method that returns `Task` can `await` other operations, and the caller can `await` the method to wait for it. The method below awaits two calls in order, so the lines print in the order the calls were made.

```csharp
await LogAsync("first");
await LogAsync("second");
Console.WriteLine("Both logged");

static async Task LogAsync(string message)
{
    await Task.Delay(1);
    Console.WriteLine($"Logged: {message}");
}
```

**Expected output**

```text
Logged: first
Logged: second
Both logged
```

### `Task<T>`

`Task<T>` represents an asynchronous operation that produces a value of type `T`. The `return` statement in an `async` method that returns `Task<T>` supplies the value, and `await` gives that value to the caller. A `Task<T>` can also be stored and awaited later.

```csharp
int total = await AddAsync(2, 3);
Console.WriteLine(total);

Task<int> pending = AddAsync(10, 20);
Console.WriteLine(await pending);

static async Task<int> AddAsync(int a, int b)
{
    await Task.Delay(1);
    return a + b;
}
```

**Expected output**

```text
5
30
```

### `ValueTask<T>`

`ValueTask<T>` is a struct that wraps either a result or a `Task<T>`. When the result is already known, no `Task` object is allocated, which reduces garbage on hot paths. A `ValueTask<T>` must be awaited once, and code that needs several awaits should convert it with `AsTask`. This example caches lengths, so the second call returns a completed `ValueTask<int>` without starting any work. The `ValueTask<T>` constructor that takes a result requires .NET Core 2.0 or later.

```csharp
var cache = new LookupCache();
Console.WriteLine(await cache.GetLengthAsync("alpha"));
Console.WriteLine(await cache.GetLengthAsync("alpha"));
Console.WriteLine(cache.ComputeCount);

class LookupCache
{
    private readonly Dictionary<string, int> values = new();

    public int ComputeCount { get; private set; }

    public ValueTask<int> GetLengthAsync(string key)
    {
        if (values.TryGetValue(key, out int cached))
        {
            return new ValueTask<int>(cached);
        }

        return new ValueTask<int>(ComputeAsync(key));
    }

    private async Task<int> ComputeAsync(string key)
    {
        await Task.Delay(1);
        ComputeCount++;
        values[key] = key.Length;
        return key.Length;
    }
}
```

**Expected output**

```text
5
5
1
```

### `async` and `await`

The `await` operator suspends the current method until its operand completes, then continues with the result. Code before the `await` runs on the calling thread, and code after it runs when the operation finishes. This example shows the order in which the lines print.

```csharp
Console.WriteLine("Start");
int length = await ReadLengthAsync("hello");
Console.WriteLine($"Length: {length}");
Console.WriteLine("Done");

static async Task<int> ReadLengthAsync(string text)
{
    await Task.Yield();
    return text.Length;
}
```

**Expected output**

```text
Start
Length: 5
Done
```

### Compiler-generated state machines

The compiler turns each `async` method into a state machine type and attaches an `AsyncStateMachineAttribute` that names that type. The state machine implements `IAsyncStateMachine`, and it stores locals across each `await`. Reflection can read the attribute, but the generated type name is an implementation detail, so the example checks only the attribute and the interface.

```csharp
using System.Reflection;
using System.Runtime.CompilerServices;

MethodInfo method = typeof(Worker).GetMethod(nameof(Worker.CountAsync))!;
AsyncStateMachineAttribute? attribute = method.GetCustomAttribute<AsyncStateMachineAttribute>();

Console.WriteLine($"Has state machine: {attribute is not null}");
Console.WriteLine($"Implements IAsyncStateMachine: {typeof(IAsyncStateMachine).IsAssignableFrom(attribute!.StateMachineType)}");
Console.WriteLine(await Worker.CountAsync());

class Worker
{
    public static async Task<int> CountAsync()
    {
        int total = 0;
        for (int i = 1; i <= 3; i++)
        {
            await Task.Yield();
            total += i;
        }

        return total;
    }
}
```

**Expected output**

```text
Has state machine: True
Implements IAsyncStateMachine: True
6
```

### `SynchronizationContext`

A `SynchronizationContext` decides where continuations run. A console application starts with no context, so `SynchronizationContext.Current` is `null`. `SetSynchronizationContext` installs a context on the current thread, and `await` captures it. The example installs a context that runs each posted callback immediately, which keeps the output deterministic.

```csharp
Console.WriteLine($"Context before: {SynchronizationContext.Current is null}");

var context = new CountingContext();
SynchronizationContext.SetSynchronizationContext(context);
Console.WriteLine($"Context after: {ReferenceEquals(SynchronizationContext.Current, context)}");

class CountingContext : SynchronizationContext
{
    public override void Post(SendOrPostCallback callback, object? state)
    {
        callback(state);
    }
}
```

**Expected output**

```text
Context before: True
Context after: True
```

### `TaskScheduler`

A `TaskScheduler` decides how and where a task runs. `TaskScheduler.Default` queues work to the thread pool, and `TaskScheduler.Current` returns the scheduler of the running task. Code outside any task also sees the default scheduler. A custom scheduler derives from `TaskScheduler` and overrides its queueing and enumeration members.

```csharp
bool onDefault = await Task.Factory.StartNew(
    () => TaskScheduler.Current == TaskScheduler.Default,
    CancellationToken.None,
    TaskCreationOptions.None,
    TaskScheduler.Default);

Console.WriteLine($"Ran on default scheduler: {onDefault}");
Console.WriteLine($"Outside a task is default: {TaskScheduler.Current == TaskScheduler.Default}");
```

**Expected output**

```text
Ran on default scheduler: True
Outside a task is default: True
```

### `ExecutionContext`

`ExecutionContext` flows ambient state, including `AsyncLocal<T>` values, from a caller into the work it starts. A child task sees the values that existed when it started. A value that the child changes does not flow back to the parent.

```csharp
var requestId = new AsyncLocal<string>();
requestId.Value = "request-1";

Task child = Task.Run(() =>
{
    Console.WriteLine($"Child sees: {requestId.Value}");
    requestId.Value = "request-2";
});

await child;
Console.WriteLine($"Parent sees: {requestId.Value}");
```

**Expected output**

```text
Child sees: request-1
Parent sees: request-1
```

### `ConfigureAwait`

`ConfigureAwait(true)` is the default and resumes the method on the captured `SynchronizationContext`. `ConfigureAwait(false)` resumes on a thread pool thread and skips the captured context. Library code usually uses `ConfigureAwait(false)`, so callers with a UI context do not pay for a return trip. The example counts how many continuations each form posts to the installed context. It uses `Task.Yield` for the captured case, because `Task.Yield` always defers the continuation to the context. Without capture, the count stays at zero whether or not the delay finishes first.

```csharp
var context = new CountingContext();
SynchronizationContext.SetSynchronizationContext(context);

int before = context.PostCount;
WithCapture().GetAwaiter().GetResult();
Console.WriteLine($"Posted with capture: {context.PostCount - before}");

before = context.PostCount;
WithoutCapture().GetAwaiter().GetResult();
Console.WriteLine($"Posted without capture: {context.PostCount - before}");

static async Task WithCapture()
{
    await Task.Yield();
}

static async Task WithoutCapture()
{
    await Task.Delay(1).ConfigureAwait(false);
}

class CountingContext : SynchronizationContext
{
    public int PostCount { get; private set; }

    public override void Post(SendOrPostCallback callback, object? state)
    {
        PostCount++;
        callback(state);
    }
}
```

**Expected output**

```text
Posted with capture: 1
Posted without capture: 0
```

### `CancellationToken`

A `CancellationToken` tells the work to stop. The owner of a `CancellationTokenSource` calls `Cancel`, and the work checks the token between steps or passes it to APIs such as `Task.Delay`. The example cancels after the third step, and the next `Task.Delay` call throws `TaskCanceledException`, which derives from `OperationCanceledException`.

```csharp
using var cts = new CancellationTokenSource();
var completedSteps = new List<int>();

try
{
    await RunStepsAsync(cts, completedSteps);
}
catch (OperationCanceledException)
{
    Console.WriteLine($"Canceled after {completedSteps.Count} steps");
}

static async Task RunStepsAsync(CancellationTokenSource cts, List<int> completedSteps)
{
    for (int step = 1; step <= 10; step++)
    {
        await Task.Delay(1, cts.Token);
        completedSteps.Add(step);
        if (step == 3)
        {
            cts.Cancel();
        }
    }
}
```

**Expected output**

```text
Canceled after 3 steps
```

### Cancellation propagation

A linked token source combines a parent token with its own token, so the linked token cancels when either one cancels. Callbacks registered with `Register` run during `Cancel`, and `Task.Delay` stops at once when its token is canceled. Pass the token down every layer of async calls so that one cancel request reaches all of the work.

```csharp
using var parent = new CancellationTokenSource();
using var linked = CancellationTokenSource.CreateLinkedTokenSource(parent.Token);
linked.Token.Register(() => Console.WriteLine("Inner work canceled"));

parent.Cancel();
Console.WriteLine($"Linked token canceled: {linked.IsCancellationRequested}");

try
{
    await Task.Delay(5000, linked.Token);
}
catch (TaskCanceledException)
{
    Console.WriteLine("Delay stopped by the parent token");
}
```

**Expected output**

```text
Inner work canceled
Linked token canceled: True
Delay stopped by the parent token
```

### Exception propagation

An exception thrown inside an `async` method is stored on the returned task. `await` rethrows the original exception. Calling `Wait` or reading `Result` on the same task throws an `AggregateException`, and its `InnerException` holds the original exception.

```csharp
try
{
    await FailAsync();
}
catch (InvalidOperationException ex)
{
    Console.WriteLine($"Await rethrew: {ex.Message}");
}

Task failing = FailAsync();
try
{
    failing.Wait();
}
catch (AggregateException ex)
{
    Console.WriteLine($"Wait wrapped: {ex.InnerException!.Message}");
}

static async Task FailAsync()
{
    await Task.Yield();
    throw new InvalidOperationException("disk full");
}
```

**Expected output**

```text
Await rethrew: disk full
Wait wrapped: disk full
```

### `Task.WhenAll`

`Task.WhenAll` returns a task that completes when every listed task completes. Its result is an array in the same order as the input tasks, not in completion order. When several tasks fault, the `await` rethrows one exception, and the task's `Exception` property holds all of them.

```csharp
int[] results = await Task.WhenAll(
    ComputeAsync(1, 30),
    ComputeAsync(2, 10),
    ComputeAsync(3, 20));
Console.WriteLine(string.Join(", ", results));

Task first = FailLaterAsync("first");
Task second = FailLaterAsync("second");
Task both = Task.WhenAll(first, second);
try
{
    await both;
}
catch (InvalidOperationException)
{
    Console.WriteLine($"Faults collected: {both.Exception!.InnerExceptions.Count}");
}

static async Task<int> ComputeAsync(int value, int delayMilliseconds)
{
    await Task.Delay(delayMilliseconds);
    return value * 10;
}

static async Task FailLaterAsync(string name)
{
    await Task.Delay(1);
    throw new InvalidOperationException($"{name} failed");
}
```

**Expected output**

```text
10, 20, 30
Faults collected: 2
```

### `Task.WhenAny`

`Task.WhenAny` returns a task whose result is the first task that completes. Use it to race work against a timeout or to take the first answer from several sources. The example races a task that is already complete against a task that never finishes, and then races a never-finishing task against a timeout.

```csharp
var neverFinishes = new TaskCompletionSource<string>();
Task<string> cached = Task.FromResult("cache hit");

Task firstDone = await Task.WhenAny(neverFinishes.Task, cached);
Console.WriteLine($"Fast task won: {ReferenceEquals(firstDone, cached)}");

Task timeout = Task.Delay(50);
Task timedOutCheck = await Task.WhenAny(neverFinishes.Task, timeout);
Console.WriteLine(ReferenceEquals(timedOutCheck, timeout) ? "Timed out" : "Completed");
```

**Expected output**

```text
Fast task won: True
Timed out
```

### Async streams

An async iterator is an `async` method that returns `IAsyncEnumerable<T>` and uses `yield return`. The caller reads it with `await foreach`. `[EnumeratorCancellation]` connects the token passed to `WithCancellation` to the iterator's parameter. Requires C# 8 (.NET Core 3.0).

```csharp
using System.Runtime.CompilerServices;

using var cts = new CancellationTokenSource();

await foreach (int square in SquaresAsync(4).WithCancellation(cts.Token))
{
    Console.WriteLine(square);
}

static async IAsyncEnumerable<int> SquaresAsync(
    int count,
    [EnumeratorCancellation] CancellationToken cancellation = default)
{
    for (int i = 1; i <= count; i++)
    {
        await Task.Yield();
        cancellation.ThrowIfCancellationRequested();
        yield return i * i;
    }
}
```

**Expected output**

```text
1
4
9
16
```

### Async disposal

`await using` disposes an object that implements `IAsyncDisposable`, and it waits for the disposal to finish before the block ends. Several framework types, including `MemoryStream`, implement `IAsyncDisposable`. The example disposes a `MemoryStream` with `await using` and then checks that it no longer accepts writes.

```csharp
var stream = new MemoryStream();
await using (stream)
{
    await stream.WriteAsync(new byte[] { 1, 2, 3 });
    Console.WriteLine($"Length before dispose: {stream.Length}");
}

Console.WriteLine($"Writable after dispose: {stream.CanWrite}");
```

**Expected output**

```text
Length before dispose: 3
Writable after dispose: False
```

### `IAsyncDisposable`

`IAsyncDisposable` declares `DisposeAsync`, which returns a `ValueTask`. A class that owns asynchronous resources implements it, and its callers use `await using` or call `DisposeAsync` directly. The example makes `DisposeAsync` safe to call twice, because the second call returns before it prints anything.

```csharp
var session = new Session("orders");
Console.WriteLine($"Opened {session.Name}");

await session.DisposeAsync();
await session.DisposeAsync();
Console.WriteLine($"Disposed: {session.IsDisposed}");

class Session : IAsyncDisposable
{
    public Session(string name)
    {
        Name = name;
    }

    public string Name { get; }

    public bool IsDisposed { get; private set; }

    public async ValueTask DisposeAsync()
    {
        if (IsDisposed)
        {
            return;
        }

        IsDisposed = true;
        await Task.Yield();
        Console.WriteLine($"Closed {Name}");
    }
}
```

**Expected output**

```text
Opened orders
Closed orders
Disposed: True
```

### Channels

A channel is a queue that lets one part of a program write values and another part read them asynchronously. `Channel.CreateUnbounded<T>` returns a channel with no capacity limit. The writer calls `Complete` when it has no more items, and `ReadAllAsync` ends after the last item is read. The `System.Threading.Channels` types ship with the .NET shared framework, so no package is needed.

```csharp
using System.Threading.Channels;

Channel<int> channel = Channel.CreateUnbounded<int>();

Task producer = Task.Run(async () =>
{
    for (int i = 1; i <= 5; i++)
    {
        await channel.Writer.WriteAsync(i);
    }

    channel.Writer.Complete();
});

await foreach (int value in channel.Reader.ReadAllAsync())
{
    Console.WriteLine($"Received {value}");
}

await producer;
```

**Expected output**

```text
Received 1
Received 2
Received 3
Received 4
Received 5
```

### Producer-consumer patterns

In a producer-consumer pattern, one or more producers write items to a shared channel, and one or more consumers read them. This example uses a bounded channel with two consumers. Each consumer adds the items it reads to its own slot in an array, so the consumers never write to the same location.

```csharp
using System.Threading.Channels;

Channel<int> channel = Channel.CreateBounded<int>(new BoundedChannelOptions(4)
{
    FullMode = BoundedChannelFullMode.Wait
});

Task producer = Task.Run(async () =>
{
    for (int i = 1; i <= 100; i++)
    {
        await channel.Writer.WriteAsync(i);
    }

    channel.Writer.Complete();
});

int[] sums = new int[2];
Task[] consumers = new Task[2];
for (int c = 0; c < consumers.Length; c++)
{
    int id = c;
    consumers[id] = Task.Run(async () =>
    {
        await foreach (int item in channel.Reader.ReadAllAsync())
        {
            sums[id] += item;
        }
    });
}

await Task.WhenAll(consumers.Append(producer));
Console.WriteLine($"Total: {sums.Sum()}");
```

**Expected output**

```text
Total: 5050
```

### Backpressure

Backpressure limits how far a producer can run ahead of a consumer. A bounded channel holds at most its capacity of items. With `BoundedChannelFullMode.Wait`, which is the default, `WriteAsync` waits until the consumer frees a slot. `TryWrite` never waits and returns `false` when the channel is full. The example shows a full channel refusing a write until one item is read.

```csharp
using System.Threading.Channels;

Channel<int> channel = Channel.CreateBounded<int>(2);

Console.WriteLine(channel.Writer.TryWrite(1));
Console.WriteLine(channel.Writer.TryWrite(2));
Console.WriteLine(channel.Writer.TryWrite(3));

channel.Reader.TryRead(out int first);
Console.WriteLine(channel.Writer.TryWrite(3));
Console.WriteLine($"First read: {first}");
```

**Expected output**

```text
True
True
False
True
First read: 1
```

### Structured concurrency concepts

Structured concurrency keeps child tasks inside a scope. The scope does not return until every child has finished, and a failure in one child cancels its siblings. C# has no `scope` keyword, so this example uses a shared `CancellationTokenSource` and `Task.WhenAll` to build the pattern. The first child fails and cancels the scope, the second child stops, and the method returns only after both children finish.

```csharp
await RunScopeAsync();

static async Task RunScopeAsync()
{
    using var scope = new CancellationTokenSource();

    Task failing = Task.Run(async () =>
    {
        await Task.Delay(10);
        Console.WriteLine("Child 1 failed");
        scope.Cancel();
        throw new InvalidOperationException("boom");
    });

    Task waiting = Task.Run(async () =>
    {
        try
        {
            await Task.Delay(10_000, scope.Token);
            Console.WriteLine("Child 2 finished");
        }
        catch (OperationCanceledException)
        {
            Console.WriteLine("Child 2 canceled");
        }
    });

    try
    {
        await Task.WhenAll(failing, waiting);
    }
    catch (InvalidOperationException ex)
    {
        Console.WriteLine($"Scope failed: {ex.Message}");
    }

    Console.WriteLine("All children completed");
}
```

**Expected output**

```text
Child 1 failed
Child 2 canceled
Scope failed: boom
All children completed
```

## Common pitfalls

- Marking a method `async void` outside an event handler. The caller cannot await it, and an unhandled exception crashes the process. Return `Task` instead.
- Calling `Result` or `Wait()` on a task from code that runs on a `SynchronizationContext`. The thread blocks while the continuation waits for that same thread, so the program deadlocks. Use `await`, or call `ConfigureAwait(false)` inside library code.
- Calling an async method without `await` and without keeping the task. The code continues before the work finishes, and any exception is lost. Await the task, or store it and observe its result.
- Passing no `CancellationToken` through the call chain. Cancel requests have no effect, and the work runs to completion. Accept a token in each async method and pass it to every awaited call.
- Checking `IsCancellationRequested` in a loop that never runs the check. Cancellation takes effect only at the next check. Call `ThrowIfCancellationRequested` at the start of each step.
- Awaiting a `ValueTask<T>` twice or from two places. The behavior is undefined, and the result can be wrong. Call `AsTask` when the result needs several awaits.
- Catching only the first exception from `Task.WhenAll`. The other exceptions are unobserved. Read `Exception.InnerExceptions` on the combined task to see every failure.
- Writing to an unbounded channel faster than it is read. Memory grows until the process runs out of it. Use a bounded channel with `BoundedChannelFullMode.Wait` so that `WriteAsync` slows the producer.
- Never calling `Writer.Complete` after the last item. The consumer's `ReadAllAsync` loop waits forever. Call `Complete` in a `finally` block, or after the producer loop.
- Using `Task.Run` to wrap an I/O-bound call that already has an async API. The call holds a thread pool thread while it waits, which wastes threads under load. Await the async API directly.
- Using `using` on an `IAsyncDisposable` object. The compiler reports an error, and the disposal is not awaited. Use `await using` so that `DisposeAsync` completes before the block exits.

## Mastery challenge

Build a high-throughput asynchronous file-processing pipeline.
