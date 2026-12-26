# .NET Memory Management

## Concept

The runtime keeps value type locals on the stack and creates reference type objects on the managed heap. Stack memory for a method's locals is released when the method returns. A managed heap object stays in memory while at least one reference can reach it. The garbage collector (GC) finds objects that no reference can reach and reclaims their memory. This reclamation process is garbage collection. The stack and heap split describes the usual behavior, not a language rule. The JIT compiler may place a value type somewhere else, but the copy and reference semantics stay the same.

Garbage collection is generational. New objects start in generation 0, and objects that survive a collection move to generation 1, then generation 2. The collector checks young generations more often because most objects die young. Objects of 85,000 bytes or more go to the Large Object Heap (LOH). Pinned arrays that must not move go to the Pinned Object Heap (POH). The collector chooses between workstation and server modes, and between concurrent and non-concurrent background collection, based on the runtime configuration.

Some resources live outside the managed heap, such as file handles, sockets, and native memory. The garbage collector does not release these resources on a schedule that your code controls. `IDisposable` gives callers a deterministic `Dispose` method for this purpose. A finalizer runs on the finalizer thread after the collector finds the object unreachable, so its timing is not predictable. Use `Dispose` for prompt cleanup and treat the finalizer as a backup.

Most memory problems come from holding references longer than the program needs them, such as a static list that keeps growing or an event subscription that is never removed. Reducing allocations matters on hot paths, but measuring the allocations first shows which ones matter.

## Syntax

```text
<type-name> <variable-name> = new <type-name>(<arguments>);
using <type-name> <variable-name> = <disposable-expression>;
using (<type-name> <variable-name> = <disposable-expression>) <statement-block>
```

The `new` expression allocates a reference type object on the managed heap, and a value type created with `new` does not allocate on its own. A `using` declaration disposes its variable at the end of the enclosing block. The `using` statement disposes its variable at the end of the statement block. The variable type must implement `IDisposable` or `IAsyncDisposable`. The compiler calls `Dispose` even when an exception leaves the block early.

## Use cases

### Stack vs. heap

Value types copy when you assign them, so changing the copy leaves the original unchanged. Reference types copy only the reference, so two variables can change the same object. This example shows both behaviors.

```csharp
Point p = new Point { X = 1, Y = 2 };
Point copy = p;
copy.X = 10;

Node n = new Node { Value = 3 };
Node alias = n;
alias.Value = 30;

Console.WriteLine($"p.X={p.X}, copy.X={copy.X}");
Console.WriteLine($"n.Value={n.Value}, alias.Value={alias.Value}");
Console.WriteLine($"Same object: {ReferenceEquals(n, alias)}");

struct Point
{
    public int X;
    public int Y;
}

class Node
{
    public int Value;
}
```

**Expected output**

```text
p.X=1, copy.X=10
n.Value=30, alias.Value=30
Same object: True
```

### Managed heap

The managed heap holds reference type objects. `GC.GetGeneration` reports the generation that holds an object. A new object starts in generation 0.

```csharp
var node = new Node { Value = 42 };
Console.WriteLine($"Value: {node.Value}");
Console.WriteLine($"Generation of new object: {GC.GetGeneration(node)}");

class Node
{
    public int Value;
}
```

**Expected output**

```text
Value: 42
Generation of new object: 0
```

### Object allocation

The `new` operator on a class allocates memory on the managed heap. `GC.GetAllocatedBytesForCurrentThread` returns the total bytes that the current thread has allocated so far. Subtracting two readings shows how many bytes a statement allocated. The check uses a threshold because the exact array overhead depends on the platform. A struct created on the stack allocates no managed heap bytes.

```csharp
long before = GC.GetAllocatedBytesForCurrentThread();
var values = new int[100];
long arrayBytes = GC.GetAllocatedBytesForCurrentThread() - before;

before = GC.GetAllocatedBytesForCurrentThread();
var point = new Point(1, 2);
long structBytes = GC.GetAllocatedBytesForCurrentThread() - before;

Console.WriteLine($"Array length: {values.Length}");
Console.WriteLine($"Array allocated at least 400 bytes: {arrayBytes >= 400}");
Console.WriteLine($"Struct allocated no bytes: {structBytes == 0}");
Console.WriteLine($"Point X: {point.X}");

struct Point
{
    public int X;
    public int Y;

    public Point(int x, int y)
    {
        X = x;
        Y = y;
    }
}
```

**Expected output**

```text
Array length: 100
Array allocated at least 400 bytes: True
Struct allocated no bytes: True
Point X: 1
```

### Garbage collection

`GC.Collect` starts a collection on demand. `GC.CollectionCount(0)` returns the number of generation 0 collections so far. Each call to `GC.Collect` increases that count. Application code rarely needs to call `GC.Collect`, because the runtime starts collections when allocation pressure requires them.

```csharp
int before = GC.CollectionCount(0);

for (int i = 0; i < 1000; i++)
{
    var temp = new byte[1024];
    temp[0] = (byte)i;
}

GC.Collect();
int after = GC.CollectionCount(0);

Console.WriteLine($"Generation 0 collections increased: {after > before}");
```

**Expected output**

```text
Generation 0 collections increased: True
```

### GC generations

Objects move to an older generation each time they survive a collection. `GC.MaxGeneration` returns the highest generation number, which is 2 on .NET 10. A forced `GC.Collect` call with no arguments collects every generation, so the object below moves up one generation on each call.

```csharp
var session = new object();
Console.WriteLine($"New object: generation {GC.GetGeneration(session)}");

GC.Collect();
Console.WriteLine($"After one collection: generation {GC.GetGeneration(session)}");

GC.Collect();
Console.WriteLine($"After two collections: generation {GC.GetGeneration(session)}");

Console.WriteLine($"Highest generation: {GC.MaxGeneration}");
```

**Expected output**

```text
New object: generation 0
After one collection: generation 1
After two collections: generation 2
Highest generation: 2
```

### Large Object Heap

The Large Object Heap (LOH) holds objects of 85,000 bytes or more. The runtime reports every LOH object as generation 2. The LOH is collected only with generation 2, so large temporary arrays add cost to full collections. The threshold can be changed with the `System.GC.LOHThreshold` runtime setting.

```csharp
var small = new byte[1_000];
var large = new byte[100_000];

Console.WriteLine($"Small array generation: {GC.GetGeneration(small)}");
Console.WriteLine($"Large array generation: {GC.GetGeneration(large)}");
Console.WriteLine($"Large array length: {large.Length}");
```

**Expected output**

```text
Small array generation: 0
Large array generation: 2
Large array length: 100000
```

### Pinned Object Heap

The Pinned Object Heap (POH) holds arrays that you pin for a long time, such as buffers passed to native code. `GC.AllocateArray` with `pinned: true` places the array on the POH, so the collector never moves it. The `pinned` parameter requires .NET 5 or later. Like the LOH, the POH reports generation 2.

```csharp
byte[] buffer = GC.AllocateArray<byte>(1024, pinned: true);

Console.WriteLine($"Pinned array length: {buffer.Length}");
Console.WriteLine($"Generation of pinned array: {GC.GetGeneration(buffer)}");
```

**Expected output**

```text
Pinned array length: 1024
Generation of pinned array: 2
```

### Garbage collection modes

The garbage collector runs in workstation mode or server mode. Workstation mode suits client apps and single-user tools. Server mode uses one collector per core and suits throughput-heavy services. `GCSettings.IsServerGC` reports the mode in use. `GCSettings.LatencyMode` reports the current latency setting, and `GCLatencyMode.SustainedLowLatency` asks the collector to avoid blocking full collections when it can.

```csharp
using System.Runtime;

Console.WriteLine($"Server GC: {GCSettings.IsServerGC}");
Console.WriteLine($"Latency mode: {GCSettings.LatencyMode}");

GCSettings.LatencyMode = GCLatencyMode.SustainedLowLatency;
Console.WriteLine($"Latency mode after change: {GCSettings.LatencyMode}");
```

**Expected output**

```text
Server GC: False
Latency mode: Interactive
Latency mode after change: SustainedLowLatency
```

### Finalization

A finalizer is a method named with a tilde, such as `~Resource()`. The garbage collector calls it on the finalizer thread after the object becomes unreachable. `GC.WaitForPendingFinalizers` blocks until the queued finalizers finish. This example uses a counter to show that the finalizer ran.

```csharp
CreateResource();
Console.WriteLine($"Before collection: {Resource.FinalizedCount}");

GC.Collect();
GC.WaitForPendingFinalizers();
Console.WriteLine($"After collection: {Resource.FinalizedCount}");

static void CreateResource()
{
    _ = new Resource();
}

class Resource
{
    public static int FinalizedCount;

    ~Resource()
    {
        FinalizedCount++;
    }
}
```

**Expected output**

```text
Before collection: 0
After collection: 1
```

### `IDisposable`

`IDisposable` declares one method, `Dispose`, which releases resources at a time the caller chooses. The `using` declaration calls `Dispose` when the scope ends. The output shows that `Dispose` runs after the last line of work.

```csharp
using var logger = new Logger("audit");
logger.Write("start");
Console.WriteLine("Work done");

class Logger : IDisposable
{
    private readonly string _name;

    public Logger(string name)
    {
        _name = name;
        Console.WriteLine($"Opened {_name}");
    }

    public void Write(string message)
    {
        Console.WriteLine($"{_name}: {message}");
    }

    public void Dispose()
    {
        Console.WriteLine($"Closed {_name}");
    }
}
```

**Expected output**

```text
Opened audit
audit: start
Work done
Closed audit
```

### Dispose pattern

The Dispose pattern separates managed cleanup from unmanaged cleanup. The public `Dispose` method calls `Dispose(true)` and then `GC.SuppressFinalize(this)`, so the finalizer does not run again. The finalizer calls `Dispose(false)` to free only unmanaged memory. The `_disposed` flag makes a second call return without doing work.

```csharp
using System.Runtime.InteropServices;

var buffer = new NativeBuffer(16);
buffer.Dispose();
buffer.Dispose();
Console.WriteLine("Dispose called twice");

class NativeBuffer : IDisposable
{
    private IntPtr _handle;
    private bool _disposed;

    public NativeBuffer(int size)
    {
        _handle = Marshal.AllocHGlobal(size);
    }

    public void Dispose()
    {
        Dispose(disposing: true);
        GC.SuppressFinalize(this);
    }

    protected virtual void Dispose(bool disposing)
    {
        if (_disposed)
        {
            return;
        }

        if (disposing)
        {
            Console.WriteLine("Managed resources released");
        }

        Marshal.FreeHGlobal(_handle);
        _handle = IntPtr.Zero;
        _disposed = true;
        Console.WriteLine("Native memory freed");
    }

    ~NativeBuffer()
    {
        Dispose(disposing: false);
    }
}
```

**Expected output**

```text
Managed resources released
Native memory freed
Dispose called twice
```

### `using` declarations

A `using` declaration disposes its variable when the enclosing method returns. The writer below closes and flushes the file before the caller reads it. `using` declarations require C# 8 (.NET Core 3.0).

```csharp
string path = Path.Combine(Path.GetTempPath(), "memory-report-demo.txt");

try
{
    WriteReport(path);
    Console.WriteLine($"Line read back: {File.ReadAllLines(path)[0]}");
}
finally
{
    File.Delete(path);
}

static void WriteReport(string path)
{
    using var writer = new StreamWriter(path);
    writer.WriteLine("Allocation report");
    Console.WriteLine("Report written");
}
```

**Expected output**

```text
Report written
Line read back: Allocation report
```

### Weak references

A `WeakReference<T>` holds its target without keeping it alive. `TryGetTarget` returns `true` while the target is still in memory. The example keeps one strong reference to a payload, then creates a second payload that only the weak reference points to. After a collection, the weak reference to the second payload returns `false`.

```csharp
var holder = new Payload();
var weak = new WeakReference<Payload>(holder);
Console.WriteLine($"Alive while referenced: {weak.TryGetTarget(out _)}");

WeakReference<Payload> dropped = CreateWeakOnly();
GC.Collect();
GC.WaitForPendingFinalizers();
GC.Collect();
Console.WriteLine($"Alive without a strong reference: {dropped.TryGetTarget(out _)}");

static WeakReference<Payload> CreateWeakOnly()
{
    var payload = new Payload();
    return new WeakReference<Payload>(payload);
}

class Payload
{
    public byte[] Data = new byte[1024];
}
```

**Expected output**

```text
Alive while referenced: True
Alive without a strong reference: False
```

### Object pooling

An object pool keeps returned objects and hands them out again, which avoids repeated allocation. The pool below creates a new buffer only when no free buffer exists. The `Created` count shows how many buffers the pool allocated. The `Microsoft.Extensions.ObjectPool` package provides a production pool with the same idea.

```csharp
var pool = new BufferPool();

for (int i = 0; i < 3; i++)
{
    PooledBuffer buffer = pool.Rent();
    buffer.Chars[0] = 'x';
    pool.Return(buffer);
}

Console.WriteLine($"Buffers created: {pool.Created}");

class PooledBuffer
{
    public char[] Chars { get; } = new char[256];
}

class BufferPool
{
    private readonly Stack<PooledBuffer> _free = new();

    public int Created { get; private set; }

    public PooledBuffer Rent()
    {
        if (_free.Count > 0)
        {
            return _free.Pop();
        }

        Created++;
        return new PooledBuffer();
    }

    public void Return(PooledBuffer buffer)
    {
        _free.Push(buffer);
    }
}
```

**Expected output**

```text
Buffers created: 1
```

### Memory leaks

In .NET, a memory leak means an object stays reachable when the program no longer needs it. An event subscription is a common cause, because the publisher's delegate keeps the subscriber alive. This example subscribes one subscriber and never unsubscribes it. The second subscriber unsubscribes before it returns. `GC.KeepAlive` keeps the publisher reachable until the end, so the first subscriber stays reachable through the event.

```csharp
var publisher = new Publisher();
WeakReference<Subscriber> leaked = SubscribeAndForget(publisher);
WeakReference<Subscriber> cleaned = SubscribeAndUnsubscribe(publisher);

GC.Collect();
GC.WaitForPendingFinalizers();
GC.Collect();
GC.KeepAlive(publisher);

Console.WriteLine($"Forgotten subscriber alive: {leaked.TryGetTarget(out _)}");
Console.WriteLine($"Unsubscribed subscriber alive: {cleaned.TryGetTarget(out _)}");

static WeakReference<Subscriber> SubscribeAndForget(Publisher publisher)
{
    var subscriber = new Subscriber();
    publisher.Changed += subscriber.OnChanged;
    return new WeakReference<Subscriber>(subscriber);
}

static WeakReference<Subscriber> SubscribeAndUnsubscribe(Publisher publisher)
{
    var subscriber = new Subscriber();
    publisher.Changed += subscriber.OnChanged;
    publisher.Changed -= subscriber.OnChanged;
    return new WeakReference<Subscriber>(subscriber);
}

class Publisher
{
    public event EventHandler? Changed;

    public void Raise()
    {
        Changed?.Invoke(this, EventArgs.Empty);
    }
}

class Subscriber
{
    public void OnChanged(object? sender, EventArgs e)
    {
    }
}
```

**Expected output**

```text
Forgotten subscriber alive: True
Unsubscribed subscriber alive: False
```

### Allocation profiling

Allocation profiling compares the bytes a code path allocates. The `Measure` helper reads the thread's allocation counter before and after an action. Repeated string concatenation creates a new string on every step, while `StringBuilder` reuses one buffer. The result shows which version allocates more.

```csharp
using System.Text;

string[] words = Enumerable.Range(0, 200).Select(i => "item" + i).ToArray();

long concatBytes = Measure(() => JoinWithConcatenation(words));
long builderBytes = Measure(() => JoinWithBuilder(words));

Console.WriteLine($"Concatenation allocated more bytes: {concatBytes > builderBytes}");

static long Measure(Action action)
{
    long before = GC.GetAllocatedBytesForCurrentThread();
    action();
    return GC.GetAllocatedBytesForCurrentThread() - before;
}

static string JoinWithConcatenation(string[] items)
{
    string result = "";
    foreach (string item in items)
    {
        result += item + ",";
    }

    return result;
}

static string JoinWithBuilder(string[] items)
{
    var builder = new StringBuilder();
    foreach (string item in items)
    {
        builder.Append(item).Append(',');
    }

    return builder.ToString();
}
```

**Expected output**

```text
Concatenation allocated more bytes: True
```

### GC performance tuning

GC settings in the project file select the collector mode. Server GC is set with `<ServerGarbageCollection>`, and concurrent GC is set with `<ConcurrentGarbageCollection>`. `GC.TryStartNoGCRegion` asks the runtime to avoid collections until the program allocates the requested number of bytes. Call `GC.EndNoGCRegion` to end the region. Measure each setting with a profiler or BenchmarkDotNet before you keep it.

Requires `<ServerGarbageCollection>true</ServerGarbageCollection>` in the project file.
```csharp
using System.Runtime;

Console.WriteLine($"Server GC: {GCSettings.IsServerGC}");

bool started = GC.TryStartNoGCRegion(10 * 1024 * 1024);
Console.WriteLine($"No GC region started: {started}");

int[][] work = new int[100][];
for (int i = 0; i < work.Length; i++)
{
    work[i] = new int[1000];
}

Console.WriteLine($"No GC region in effect: {GCSettings.LatencyMode == GCLatencyMode.NoGCRegion}");

if (started)
{
    GC.EndNoGCRegion();
}
```

**Expected output**

```text
Server GC: True
No GC region started: True
No GC region in effect: True
```

## Common pitfalls

- Calling `GC.Collect` inside a request loop or hot path. Each forced collection pauses the threads that the runtime suspends, so latency rises with each call. Remove the call and let the runtime schedule collections, then measure with a profiler.
- Keeping objects in a static list, cache, or event subscription after the program no longer uses them. Memory grows over time and the garbage collector cannot free the objects. Remove the reference when the work ends, or use `WeakReference<T>` for a cache that may shrink.
- Forgetting to unsubscribe from an event. The publisher keeps the subscriber alive, so the subscriber and everything it references stay in memory. Unsubscribe with `-=` when the subscriber's lifetime ends.
- Depending on a finalizer to close a file or release a handle. The finalizer runs at an unpredictable time, so the file can stay locked for a long time. Implement `IDisposable` and call `Dispose` through a `using` declaration.
- Omitting `GC.SuppressFinalize(this)` after `Dispose`. The finalizer then runs for an object that is already cleaned up, which adds work to the finalizer thread. Call `GC.SuppressFinalize` at the end of the public `Dispose` method.
- Disposing an object and then using it. Most types throw `ObjectDisposedException` when a method runs after `Dispose`, and the failure appears only on the code path that runs late. Keep the object's scope inside the `using` block.
- Returning a pooled object without clearing its state. The next caller sees old data, which causes wrong results that vary by call order. Reset the fields before `Return`, and use `ArrayPool<T>.Shared.Return(array, clearArray: true)` for arrays that hold sensitive data.
- Keeping a rented pool object after `Return`. Two callers then share the same object, so one caller's writes appear in the other's data. Stop using the object after you return it.
- Pinning many objects for long periods. The Pinned Object Heap cannot compact, so the free space becomes fragmented and the heap grows. Pin only for the duration of a native call, and allocate long-lived native buffers with `NativeMemory` instead.
- Allocating large arrays in a loop. Each array of 85,000 bytes or more goes to the LOH, and LOH memory is reclaimed only in generation 2 collections. Reuse the arrays with `ArrayPool<T>` or allocate them once.
- Measuring allocations in a Debug build. The Debug build keeps extra temporary values alive, so the counts differ from a Release build. Compare allocation counts in Release, and confirm the numbers with a profiler.

## Mastery challenge

Diagnose and eliminate excessive allocations in an application.
