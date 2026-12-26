# Multithreading

## Concept

A process is an operating system unit with its own memory space. A thread is the unit of execution that the operating system schedules inside a process. Threads in one process share the same objects on the managed heap, so they can read and write the same data. That sharing makes parallel work fast, and it also creates the race conditions, deadlocks, and other failures covered on this page.

The .NET runtime offers two ways to run code on threads. The `Thread` class creates a thread that you control directly, and the `ThreadPool` reuses a set of worker threads for short work items. The Task Parallel Library (TPL) builds on the thread pool with `Task`, `Parallel.For`, and `Parallel.ForEach`. Most application code uses the TPL and does not create threads by hand.

Shared data needs coordination. A critical section is a block of code that only one thread may run at a time. The `lock` statement, `Monitor`, `Mutex`, `SemaphoreSlim`, and `ReaderWriterLockSlim` each limit how many threads may enter such a block. `Interlocked` and `Volatile` operate on single variables without a lock, and they set the memory ordering rules that the processor and the compiler must follow.

Coordination has failure modes of its own. A deadlock happens when threads wait on each other forever. A livelock happens when threads keep reacting to each other and make no progress. Thread starvation happens when a thread cannot get CPU time or a lock for a long time. The `System.Collections.Concurrent` namespace provides thread-safe collections for common shared data.

## Syntax

```text
new Thread(<thread-start-method>).Start();
lock (<private-reference-object>)
{
    <statements>
}
Interlocked.<operation>(ref <variable>, <value>);
Volatile.Read(ref <variable>);
```

`new Thread` takes a delegate that matches `ThreadStart`, and `Start` begins execution on a new thread. The `lock` statement takes a reference-type object and releases it when the block ends, including when an exception leaves the block. The `Interlocked` and `Volatile` methods take a `ref` argument, so they operate on the storage location of a variable or field. Call `Join` to wait for a thread to finish before you read the results that it produced.

## Use cases

### Processes vs. threads

Threads in one process share the same heap, so every thread can read and write the same array. Each thread keeps its own stack locals, so each lambda in this example captures its own copy of `index`. A loop body declares a new local on every iteration, which gives each thread a separate value.

```csharp
int[] results = new int[4];
var threads = new List<Thread>();

for (int i = 0; i < results.Length; i++)
{
    int index = i; // Each lambda captures its own copy of this value.
    threads.Add(new Thread(() => results[index] = index * index));
}

foreach (Thread thread in threads)
{
    thread.Start();
}

foreach (Thread thread in threads)
{
    thread.Join();
}

Console.WriteLine(string.Join(", ", results));
```

**Expected output**

```text
0, 1, 4, 9
```

### Thread lifecycle

A `Thread` moves through states such as `Unstarted`, `Running`, and `Stopped`. `ThreadState` reports the current state, and `IsAlive` is `true` only while the thread is running. A thread that has stopped cannot be started again, so `Start` throws `ThreadStateException`.

```csharp
var thread = new Thread(() => Thread.Sleep(50));
Console.WriteLine(thread.ThreadState);

thread.Start();
thread.Join();
Console.WriteLine(thread.ThreadState);
Console.WriteLine(thread.IsAlive);

try
{
    thread.Start();
}
catch (ThreadStateException)
{
    Console.WriteLine("A stopped thread cannot start again.");
}
```

**Expected output**

```text
Unstarted
Stopped
False
A stopped thread cannot start again.
```

### `ThreadPool`

The thread pool keeps a set of reusable worker threads and runs queued work items on them. `ThreadPool.QueueUserWorkItem` queues a callback, and each callback signals a `CountdownEvent` when it finishes. Use the pool for short work, because each work item holds a pool thread until it returns.

```csharp
int workItems = 5;
int[] results = new int[workItems];
using var finished = new CountdownEvent(workItems);

for (int i = 0; i < workItems; i++)
{
    int index = i;
    ThreadPool.QueueUserWorkItem(_ =>
    {
        results[index] = index + 1;
        finished.Signal();
    });
}

finished.Wait();
Console.WriteLine(string.Join(", ", results));
```

**Expected output**

```text
1, 2, 3, 4, 5
```

### Task Parallel Library

The Task Parallel Library runs work through `Task` objects. `Task.Run` queues a delegate to the thread pool and returns a `Task<T>` that carries the result. `Task.WaitAll` blocks until every listed task completes, so reading `Result` afterward does not block.

```csharp
Task<int> lowHalf = Task.Run(() => Enumerable.Range(1, 10).Sum());
Task<int> highHalf = Task.Run(() => Enumerable.Range(11, 10).Sum());

Task.WaitAll(lowHalf, highHalf);

Console.WriteLine(lowHalf.Result);
Console.WriteLine(highHalf.Result);
```

**Expected output**

```text
55
155
```

### Parallel loops

`Parallel.For` and `Parallel.ForEach` split loop iterations across thread pool threads. Iterations can run in any order and on any thread, so each iteration writes only to its own array slot. The program prints each array after its loop ends, so the output order does not depend on scheduling.

```csharp
int[] squares = new int[8];
Parallel.For(0, squares.Length, i => squares[i] = i * i);
Console.WriteLine(string.Join(", ", squares));

string[] words = { "delta", "alpha", "charlie", "bravo" };
string[] upper = new string[words.Length];
Parallel.ForEach(Enumerable.Range(0, words.Length), i => upper[i] = words[i].ToUpperInvariant());
Console.WriteLine(string.Join(", ", upper));
```

**Expected output**

```text
0, 1, 4, 9, 16, 25, 36, 49
DELTA, ALPHA, CHARLIE, BRAVO
```

### Race conditions

A race condition happens when the result depends on the timing of two threads. Each thread here reads `balance`, waits at a `Barrier` until both threads have read it, and then writes a new value based on its stale read. The barrier forces this interleaving on every run, so one deposit is lost.

```csharp
int balance = 100;
using var bothRead = new Barrier(2);

Thread alice = new Thread(() =>
{
    int snapshot = balance;
    bothRead.SignalAndWait();
    balance = snapshot + 50;
});

Thread bob = new Thread(() =>
{
    int snapshot = balance;
    bothRead.SignalAndWait();
    balance = snapshot + 30;
});

alice.Start();
bob.Start();
alice.Join();
bob.Join();

Console.WriteLine($"Lost update: {balance != 180}");
Console.WriteLine($"Balance is 150 or 130: {balance is 150 or 130}");
```

**Expected output**

```text
Lost update: True
Balance is 150 or 130: True
```

### Critical sections

A critical section is the code that reads and writes shared state, and it must run on one thread at a time. This example wraps the read-modify-write in a `lock` on a private object. Four threads make 100,000 deposits each, and the final balance is exact.

```csharp
var account = new Account();
var threads = new List<Thread>();

for (int i = 0; i < 4; i++)
{
    threads.Add(new Thread(() =>
    {
        for (int n = 0; n < 100_000; n++)
        {
            account.Deposit(1);
        }
    }));
}

foreach (Thread thread in threads)
{
    thread.Start();
}

foreach (Thread thread in threads)
{
    thread.Join();
}

Console.WriteLine(account.Balance);

class Account
{
    private readonly object gate = new();
    private int balance = 100;

    public void Deposit(int amount)
    {
        lock (gate)
        {
            balance += amount; // Only one thread runs this line at a time.
        }
    }

    public int Balance
    {
        get
        {
            lock (gate)
            {
                return balance;
            }
        }
    }
}
```

**Expected output**

```text
400100
```

### Locks

The `lock` statement blocks until the calling thread holds the lock object, runs the block, and releases the lock. The compiler expands it into `Monitor.Enter` and `Monitor.Exit` inside a `try` and `finally`. `System.Threading.Lock` is a dedicated lock type, and the `lock` statement on it requires C# 13 (.NET 9).

```csharp
Lock gate = new();
int counter = 0;

Parallel.For(0, 1000, _ =>
{
    lock (gate)
    {
        counter++;
    }
});

Console.WriteLine(counter);
```

**Expected output**

```text
1000
```

### `Monitor`

`Monitor` provides the locking primitive behind `lock`. `Monitor.Wait` releases the lock and blocks until another thread calls `Monitor.Pulse`, which lets one thread hand a value to another. The `while` loop rechecks the condition after each wake-up, because a waiting thread can wake without a matching `Pulse`.

```csharp
var mailbox = new Mailbox();
string? received = null;

Thread receiver = new Thread(() => received = mailbox.Receive());
receiver.Start();
mailbox.Send("hello");
receiver.Join();

Console.WriteLine($"Received: {received}");

class Mailbox
{
    private readonly object sync = new();
    private string? message;

    public void Send(string text)
    {
        Monitor.Enter(sync);
        try
        {
            message = text;
            Monitor.Pulse(sync);
        }
        finally
        {
            Monitor.Exit(sync);
        }
    }

    public string Receive()
    {
        Monitor.Enter(sync);
        try
        {
            while (message is null)
            {
                Monitor.Wait(sync);
            }

            string result = message;
            message = null;
            return result;
        }
        finally
        {
            Monitor.Exit(sync);
        }
    }
}
```

**Expected output**

```text
Received: hello
```

### `Mutex`

`Mutex` is an operating system object that can coordinate threads in one process or separate processes when it has a name. This example uses an unnamed mutex, so only the threads in this process share it. `ReleaseMutex` must run on the thread that acquired the mutex, and the `finally` block makes sure that happens even when the protected code throws. A mutex costs more than `lock`, so prefer `lock` when the threads share one process.

```csharp
using var mutex = new Mutex();
int shared = 0;
var threads = new List<Thread>();

for (int i = 0; i < 4; i++)
{
    threads.Add(new Thread(() =>
    {
        for (int n = 0; n < 1000; n++)
        {
            mutex.WaitOne();
            try
            {
                shared++;
            }
            finally
            {
                mutex.ReleaseMutex();
            }
        }
    }));
}

foreach (Thread thread in threads)
{
    thread.Start();
}

foreach (Thread thread in threads)
{
    thread.Join();
}

Console.WriteLine(shared);
```

**Expected output**

```text
4000
```

### `SemaphoreSlim`

`SemaphoreSlim` limits how many threads may enter a section at once. The constructor takes the initial count and the maximum count. `Wait` takes a permit, `Release` returns permits, and `Wait(0)` returns `false` at once when no permit is free. Use `WaitAsync` instead of `Wait` in asynchronous code.

```csharp
var slots = new SemaphoreSlim(2, 2);
Console.WriteLine(slots.CurrentCount);

slots.Wait();
slots.Wait();
Console.WriteLine(slots.CurrentCount);
Console.WriteLine(slots.Wait(0));

slots.Release(2);
Console.WriteLine(slots.CurrentCount);
```

**Expected output**

```text
2
0
False
2
```

### `ReaderWriterLockSlim`

`ReaderWriterLockSlim` lets many threads read shared data together, while a writer gets exclusive access. Readers call `EnterReadLock` and `ExitReadLock`, and the writer calls `EnterWriteLock` and `ExitWriteLock`. The `finally` blocks release each lock even when the protected code throws.

```csharp
using var rwLock = new ReaderWriterLockSlim();
var cache = new Dictionary<string, int>();

rwLock.EnterWriteLock();
try
{
    cache["apples"] = 3;
}
finally
{
    rwLock.ExitWriteLock();
}

int[] reads = new int[4];
Parallel.For(0, reads.Length, i =>
{
    rwLock.EnterReadLock();
    try
    {
        reads[i] = cache["apples"];
    }
    finally
    {
        rwLock.ExitReadLock();
    }
});

Console.WriteLine(string.Join(", ", reads));

rwLock.EnterWriteLock();
try
{
    cache["apples"] = 5;
}
finally
{
    rwLock.ExitWriteLock();
}

Console.WriteLine(cache["apples"]);
```

**Expected output**

```text
3, 3, 3, 3
5
```

### Atomic operations

An atomic operation completes as one indivisible step, so other threads see either the old value or the new value and never a partial update. A plain read or write of an aligned `int` is atomic. An increment such as `claimed++` is not atomic, because it reads, adds, and writes as three steps. The example below uses `Interlocked.CompareExchange`, which checks and replaces a value in one atomic step.

```csharp
int claimed = 0;
bool[] won = new bool[8];
var threads = new List<Thread>();

for (int i = 0; i < won.Length; i++)
{
    int id = i;
    threads.Add(new Thread(() =>
    {
        // Only the first thread that changes 0 to a nonzero value succeeds.
        won[id] = Interlocked.CompareExchange(ref claimed, id + 1, 0) == 0;
    }));
}

foreach (Thread thread in threads)
{
    thread.Start();
}

foreach (Thread thread in threads)
{
    thread.Join();
}

Console.WriteLine(won.Count(w => w));
Console.WriteLine(claimed is >= 1 and <= 8);
```

**Expected output**

```text
1
True
```

### `Interlocked`

`Interlocked` provides atomic methods such as `Increment`, `Add`, `Exchange`, and `CompareExchange`. Each method takes a `ref` argument and changes the variable in one step. The example below adds 40,000 increments from four threads without a lock, then swaps the total out with `Exchange`.

```csharp
int counter = 0;
var threads = new List<Thread>();

for (int i = 0; i < 4; i++)
{
    threads.Add(new Thread(() =>
    {
        for (int n = 0; n < 10_000; n++)
        {
            Interlocked.Increment(ref counter);
        }
    }));
}

foreach (Thread thread in threads)
{
    thread.Start();
}

foreach (Thread thread in threads)
{
    thread.Join();
}

Console.WriteLine(counter);

int previous = Interlocked.Exchange(ref counter, 0);
Console.WriteLine(previous);
Console.WriteLine(counter);
```

**Expected output**

```text
40000
40000
0
```

### `Volatile`

`Volatile.Read` and `Volatile.Write` access a variable with acquire and release semantics. A write with `Volatile.Write` is not reordered after earlier writes, and a read with `Volatile.Read` is not reordered before later reads. The worker below polls a stop flag with `Volatile.Read`, and the main thread clears the flag with `Volatile.Write`.

```csharp
bool keepRunning = true;

Thread worker = new Thread(() =>
{
    while (Volatile.Read(ref keepRunning))
    {
        Thread.SpinWait(1);
    }
});

worker.Start();
Volatile.Write(ref keepRunning, false);
bool stopped = worker.Join(TimeSpan.FromSeconds(5));

Console.WriteLine($"Worker stopped: {stopped}");
```

**Expected output**

```text
Worker stopped: True
```

### Deadlocks

A deadlock happens when each thread holds a lock that the other thread needs. This example makes the deadlock visible without hanging the program. Each thread holds one lock, waits at a `Barrier` so both threads hold their first lock, and then tries the other lock with `Monitor.TryEnter` and a 200 ms timeout. Both attempts fail, so the program reports the deadlock.

```csharp
object lockA = new();
object lockB = new();
using var bothHoldFirst = new Barrier(2);
bool firstGotSecond = false;
bool secondGotFirst = false;

Thread first = new Thread(() =>
{
    lock (lockA)
    {
        bothHoldFirst.SignalAndWait();
        firstGotSecond = Monitor.TryEnter(lockB, 200);
        if (firstGotSecond)
        {
            Monitor.Exit(lockB);
        }
    }
});

Thread second = new Thread(() =>
{
    lock (lockB)
    {
        bothHoldFirst.SignalAndWait();
        secondGotFirst = Monitor.TryEnter(lockA, 200);
        if (secondGotFirst)
        {
            Monitor.Exit(lockA);
        }
    }
});

first.Start();
second.Start();
first.Join();
second.Join();

Console.WriteLine($"First thread got the second lock: {firstGotSecond}");
Console.WriteLine($"Second thread got the first lock: {secondGotFirst}");
```

**Expected output**

```text
First thread got the second lock: False
Second thread got the first lock: False
```

### Livelocks

A livelock happens when threads keep changing state in response to each other and make no progress. Here each thread takes its first lock, tries the other lock without waiting, and backs off by releasing its first lock. Barriers force the same timing on every run, so the example shows three rounds in which both threads fail. Adding a delay before each retry, with a different length for each thread, breaks this cycle in real code.

```csharp
object lockA = new();
object lockB = new();
using var step = new Barrier(2);
int[] failedAttempts = new int[2];

void Attempt(int index, object mine, object theirs)
{
    for (int round = 0; round < 3; round++)
    {
        Monitor.Enter(mine);
        step.SignalAndWait(); // Both threads hold their first lock.

        if (Monitor.TryEnter(theirs, 0))
        {
            Monitor.Exit(theirs);
        }
        else
        {
            failedAttempts[index]++;
        }

        step.SignalAndWait(); // Both threads finished trying.
        Monitor.Exit(mine);   // Back off by releasing the first lock.
        step.SignalAndWait(); // Both threads released it before the next round.
    }
}

Thread first = new Thread(() => Attempt(0, lockA, lockB));
Thread second = new Thread(() => Attempt(1, lockB, lockA));
first.Start();
second.Start();
first.Join();
second.Join();

Console.WriteLine($"Thread 0 failed attempts: {failedAttempts[0]}");
Console.WriteLine($"Thread 1 failed attempts: {failedAttempts[1]}");
```

**Expected output**

```text
Thread 0 failed attempts: 3
Thread 1 failed attempts: 3
```

### Thread starvation

Thread starvation happens when work waits for a thread that is busy with other work, and the wait grows long. This example limits the thread pool to one worker. The first work item blocks that worker while it waits for a signal, so the second work item cannot start until the first gives up after 300 ms. A blocked worker that holds the only thread is a form of starvation.

```csharp
Console.WriteLine(ThreadPool.SetMinThreads(1, 1));
Console.WriteLine(ThreadPool.SetMaxThreads(1, 1));

using var gate = new ManualResetEventSlim(false);
using var finished = new CountdownEvent(2);
bool waiterTimedOut = false;
bool releaserSawTimeout = false;

ThreadPool.QueueUserWorkItem(_ =>
{
    waiterTimedOut = !gate.Wait(300); // Holds the only worker thread while it waits.
    finished.Signal();
});

ThreadPool.QueueUserWorkItem(_ =>
{
    releaserSawTimeout = waiterTimedOut;
    gate.Set();
    finished.Signal();
});

finished.Wait();
Console.WriteLine($"Waiter timed out: {waiterTimedOut}");
Console.WriteLine($"Releaser ran after the timeout: {releaserSawTimeout}");
```

**Expected output**

```text
True
True
Waiter timed out: True
Releaser ran after the timeout: True
```

### Thread-safe collections

The `System.Collections.Concurrent` namespace provides collections that handle concurrent access internally. `ConcurrentDictionary` makes each single operation safe, and `AddOrUpdate` performs the read-and-update step as one operation. The namespace is not in the implicit usings, so the example adds it.

```csharp
using System.Collections.Concurrent;

var counts = new ConcurrentDictionary<string, int>();

Parallel.For(0, 1000, i =>
{
    string key = i % 2 == 0 ? "even" : "odd";
    counts.AddOrUpdate(key, 1, (_, current) => current + 1);
});

Console.WriteLine($"even={counts["even"]}, odd={counts["odd"]}");
```

**Expected output**

```text
even=500, odd=500
```

### Concurrent algorithms

A concurrent algorithm divides the work so that threads rarely or never share writes. This example splits the sum of 1 through 1,000,000 into four ranges. Each thread sums one range and writes to its own slot in an array, and the main thread combines the slots after the loop. No lock is needed because no two threads write to the same slot.

```csharp
const int size = 1_000_000;
const int chunks = 4;
long[] partial = new long[chunks];

Parallel.For(0, chunks, c =>
{
    int start = c * (size / chunks) + 1;
    int end = start + size / chunks - 1;
    long sum = 0;
    for (int n = start; n <= end; n++)
    {
        sum += n;
    }

    partial[c] = sum; // Each chunk writes only its own slot.
});

Console.WriteLine(partial.Sum());
```

**Expected output**

```text
500000500000
```

### Memory ordering

The processor and the JIT compiler can reorder plain reads and writes when that does not change a single thread's behavior. `Volatile.Write` makes every earlier write visible before the flag is set. `Volatile.Read` makes later reads see the writes that came before the flag. The reader below waits for the flag, so it always prints the value written before the flag was set.

```csharp
int payload = 0;
bool ready = false;

Thread writer = new Thread(() =>
{
    payload = 42;                      // Write the data first.
    Volatile.Write(ref ready, true);   // Publish the flag after the data.
});

Thread reader = new Thread(() =>
{
    while (!Volatile.Read(ref ready))  // Wait for the flag.
    {
        Thread.SpinWait(1);
    }

    Console.WriteLine(payload);        // Always 42.
});

reader.Start();
writer.Start();
reader.Join();
writer.Join();
```

**Expected output**

```text
42
```

## Common pitfalls

- Calling `Start` on a thread that has already run. The program throws `ThreadStateException`. Create a new `Thread` object for each run of the work.
- Reading and writing a shared field with no lock. The totals come out low, and the number changes from run to run. Guard the read-modify-write with `lock`, or use `Interlocked` for a single variable.
- Locking on `this`, a string, or a `Type` object. Other code that locks the same object blocks without warning, and the stalls are hard to trace. Lock on a private `readonly` object, or use a `Lock` field.
- Taking two locks in a different order on different threads. Both threads wait forever, and the program hangs. Take locks in one fixed order, or use `Monitor.TryEnter` with a timeout.
- Calling `Monitor.Exit` without owning the lock. The program throws `SynchronizationLockException`. Pair every `Monitor.Enter` with a `Monitor.Exit` in a `finally` block.
- Skipping `ReleaseMutex` when the protected code throws. Other threads wait on the mutex forever. Call `ReleaseMutex` in a `finally` block.
- Blocking thread pool threads with `Thread.Sleep`, `Wait`, or `Result` inside queued work. Queued work starts late and throughput drops. Keep pool work short, and use `await` for I/O-bound work.
- Using `volatile` or `Volatile.Read` to make `count++` safe. The increments still lose updates. Use `Interlocked.Increment`, because `Volatile` only controls visibility and ordering.
- Using `Thread.Sleep` to wait until another thread finishes. The program passes on one machine and fails on another. Use `Join`, a `CountdownEvent`, or a `Barrier` to wait on a known condition.
- Assuming `Parallel.For` makes shared writes safe. Iterations that write the same variable race with each other. Give each iteration its own slot, or lock the shared write.
- Checking a `ConcurrentDictionary` key and then adding it in two separate calls. Two threads can both pass the check and do the same work twice. Use `GetOrAdd` or `AddOrUpdate` for the combined step.

## Mastery challenge

Build a thread-safe job scheduler.
