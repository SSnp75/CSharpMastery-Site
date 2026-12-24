# Collections and Data Structures

## Concept

.NET provides a collection type for each common shape of data. An array has a fixed length. `List<T>` holds an ordered sequence that grows as you add items. `Dictionary<TKey,TValue>` maps keys to values, and `HashSet<T>` tests whether an item is present. Choosing the right type depends on which operations your code runs most often, such as indexing, adding, or looking up by key.

Collections share interfaces. `IEnumerable<T>` is the minimum needed to read items in order. `ICollection<T>` adds a count and add and remove operations, `IList<T>` adds indexing, and `IReadOnlyList<T>` gives read-only access. A method parameter typed with one of these interfaces accepts every collection type that implements it, so the method does not depend on one concrete type.

Iterators built with `yield return` produce sequences on demand. Concurrent collections let several threads share one collection safely, and immutable collections never change after creation. Equality comparers decide when two keys or items match, which controls the behavior of hash-based collections. Big-O cost describes how the time for an operation grows with the number of items.

## Syntax

```text
new List<T>() { <element>, <element> }
new Dictionary<TKey, TValue>() { [<key>] = <value> }
<element-type>[] <array-name> = new <element-type>[<length>];
<element-type>[,] <grid-name> = new <element-type>[<rows>, <columns>];
```

`T`, `TKey`, and `TValue` stand for the element, key, and value types you choose. Angle brackets in the grammar form mark parts you replace. A collection initializer calls `Add` for each listed element, or assigns each `[key] = value` pair in a dictionary. A jagged array is an array of arrays, and it uses `[][]` instead of `[,]`. Examples on this page use top-level statements, which need C# 9 (.NET 5) or later.

## Use cases

### Arrays and multidimensional arrays

An array stores a fixed number of elements of one type, and its `Length` never changes after creation. A multidimensional array uses one index per dimension and is written `int[,]`. A jagged array is an array of arrays, and each inner array can have a different length. Arrays have been part of C# since version 1.0.

```csharp
int[] numbers = { 5, 3, 9 };
Console.WriteLine(numbers.Length);
Console.WriteLine(numbers[2]);

int[,] grid = new int[2, 3];
grid[1, 2] = 7;
Console.WriteLine($"{grid.GetLength(0)}x{grid.GetLength(1)}");
Console.WriteLine(grid[1, 2]);

int[][] jagged = { new[] { 1 }, new[] { 2, 3, 4 } };
Console.WriteLine(jagged[1].Length);
```

**Expected output**

```text
3
9
2x3
7
3
```

### `List<T>`

`List<T>` is a resizable array that keeps items in insertion order. It supports adding at the end with `Add`, inserting at any index, removing by value, and searching with `IndexOf` and `Contains`. Generic collections such as `List<T>` need C# 2.0 (.NET 2.0). This program adds, inserts, and removes items, then prints the result.

```csharp
var scores = new List<int> { 70, 85 };
scores.Add(92);
scores.Insert(0, 60);
scores.Remove(85);

Console.WriteLine(scores.Count);
Console.WriteLine(string.Join(", ", scores));
Console.WriteLine(scores.IndexOf(92));
Console.WriteLine(scores.Contains(70));
```

**Expected output**

```text
3
60, 70, 92
2
True
```

### `Dictionary<TKey,TValue>`

`Dictionary<TKey,TValue>` maps each unique key to one value, and it finds a key in roughly constant time. The indexer `dictionary[key]` throws `KeyNotFoundException` for a missing key. `TryGetValue` returns `false` for a missing key without throwing. Dictionaries need C# 2.0 (.NET 2.0). This program updates and reads entries, and it sorts the keys before printing because a dictionary does not guarantee an enumeration order.

```csharp
var stock = new Dictionary<string, int> { ["apple"] = 4, ["pear"] = 9 };
stock["apple"] += 1;
stock["kiwi"] = 2;

Console.WriteLine(stock["apple"]);
Console.WriteLine(stock.TryGetValue("plum", out int plum) ? plum.ToString() : "plum missing");

foreach (string key in stock.Keys.OrderBy(key => key))
{
    Console.WriteLine($"{key}={stock[key]}");
}
```

**Expected output**

```text
5
plum missing
apple=5
kiwi=2
pear=9
```

### `HashSet<T>`

`HashSet<T>` stores unique items and checks membership in roughly constant time. `Add` returns `false` when the item is already in the set, and `IntersectWith` keeps only the items that the other set also contains. `HashSet<T>` ships with .NET Framework 3.5 and later. This program adds duplicate and new tags, then intersects two sets.

```csharp
var tags = new HashSet<string> { "csharp", "dotnet" };
Console.WriteLine(tags.Add("csharp"));
Console.WriteLine(tags.Add("linq"));

var other = new HashSet<string> { "linq", "aspnet" };
tags.IntersectWith(other);

Console.WriteLine(string.Join(", ", tags.OrderBy(tag => tag)));
Console.WriteLine(tags.Count);
```

**Expected output**

```text
False
True
linq
1
```

### `SortedDictionary<TKey,TValue>`

`SortedDictionary<TKey,TValue>` keeps its entries ordered by key. It is a red-black tree, so inserts and lookups take logarithmic time, and enumeration always returns keys in sorted order. Use it when the sorted order matters more than the speed of lookups. `SortedDictionary<TKey,TValue>` needs C# 2.0 (.NET 2.0).

```csharp
var ranks = new SortedDictionary<string, int>
{
    ["gamma"] = 3,
    ["alpha"] = 1,
    ["beta"] = 2
};

foreach (var pair in ranks)
{
    Console.WriteLine($"{pair.Key}: {pair.Value}");
}

Console.WriteLine(ranks.First().Key);
```

**Expected output**

```text
alpha: 1
beta: 2
gamma: 3
alpha
```

### Queues and stacks

A `Queue<T>` is first in, first out. `Enqueue` adds an item at the back, and `Dequeue` removes the item at the front. A `Stack<T>` is last in, first out. `Push` adds an item at the top, and `Pop` removes it. Both types need C# 2.0 (.NET 2.0).

```csharp
var jobs = new Queue<string>();
jobs.Enqueue("first");
jobs.Enqueue("second");
Console.WriteLine(jobs.Dequeue());
Console.WriteLine(jobs.Peek());

var undo = new Stack<string>();
undo.Push("type a");
undo.Push("type b");
Console.WriteLine(undo.Pop());
Console.WriteLine(undo.Count);
```

**Expected output**

```text
first
second
type b
1
```

### Linked lists

`LinkedList<T>` is a doubly linked list. Each node points to the node before it and the node after it, so inserting or removing a node you already hold takes constant time. Finding an item by value takes linear time because the list must be scanned. `LinkedList<T>` needs C# 2.0 (.NET 2.0).

```csharp
var list = new LinkedList<int>();
list.AddLast(2);
list.AddLast(3);

LinkedListNode<int> one = list.AddFirst(1);
list.AddAfter(one, 15);
Console.WriteLine(string.Join(" -> ", list));

list.Remove(3);
Console.WriteLine(string.Join(" -> ", list));
```

**Expected output**

```text
1 -> 15 -> 2 -> 3
1 -> 15 -> 2
```

### Immutable collections

An immutable collection never changes after creation. Operations such as `Add` return a new collection and leave the original as it was. Immutable collections suit values that many threads read and that no thread changes. `ImmutableList<T>` is in the `System.Collections.Immutable` namespace.

```csharp
using System.Collections.Immutable;

ImmutableList<string> original = ImmutableList.Create("a", "b");
ImmutableList<string> updated = original.Add("c");

Console.WriteLine(original.Count);
Console.WriteLine(updated.Count);
```

**Expected output**

```text
2
3
```

### Concurrent collections

Concurrent collections in `System.Collections.Concurrent` allow several threads to read and write at the same time without an external lock. `ConcurrentDictionary<TKey,TValue>` and `ConcurrentQueue<T>` are examples. These types need .NET Framework 4.0 or later. This program adds to a shared counter and a queue from many threads, then prints the totals after all work finishes.

```csharp
using System.Collections.Concurrent;

var counts = new ConcurrentDictionary<string, int>();
var queue = new ConcurrentQueue<int>();

Parallel.For(0, 1000, i =>
{
    counts.AddOrUpdate("hits", 1, (key, old) => old + 1);
    queue.Enqueue(i);
});

Console.WriteLine(counts["hits"]);
Console.WriteLine(queue.Count);
```

**Expected output**

```text
1000
1000
```

### Custom collections

A custom collection implements one or more collection interfaces so that it works with `foreach` and LINQ. This `Bag<T>` class implements `IEnumerable<T>` and has an `Add` method, which lets a collection initializer fill it. The non-generic `IEnumerable` interface lives in `System.Collections`, so the file imports that namespace.

```csharp
using System.Collections;

var bag = new Bag<string> { "red", "blue", "red" };

Console.WriteLine(bag.Count);
Console.WriteLine(bag.Contains("red"));
Console.WriteLine(string.Join(", ", bag));

public class Bag<T> : IEnumerable<T>
{
    private readonly List<T> _items = new();

    public int Count => _items.Count;

    public void Add(T item)
    {
        _items.Add(item);
    }

    public bool Contains(T item)
    {
        return _items.Contains(item);
    }

    public IEnumerator<T> GetEnumerator()
    {
        return _items.GetEnumerator();
    }

    IEnumerator IEnumerable.GetEnumerator()
    {
        return GetEnumerator();
    }
}
```

**Expected output**

```text
3
True
red, blue, red
```

### `IEnumerable<T>`

`IEnumerable<T>` represents a sequence that you can read from start to end. A method that only reads items should take `IEnumerable<T>` as its parameter, so callers can pass arrays, lists, or lazy sequences. The method below sums any sequence of integers. `IEnumerable<T>` has been part of .NET since the generic types arrived in .NET 2.0.

```csharp
int[] values = { 4, 8, 15 };
Console.WriteLine(Total(values));

var list = new List<int> { 1, 2 };
Console.WriteLine(Total(list));

Console.WriteLine(Total(Enumerable.Range(1, 4)));

static int Total(IEnumerable<int> numbers)
{
    int sum = 0;
    foreach (int number in numbers)
    {
        sum += number;
    }
    return sum;
}
```

**Expected output**

```text
27
3
10
```

### `ICollection<T>`

`ICollection<T>` extends `IEnumerable<T>` with `Count`, `Add`, `Remove`, `Contains`, and `Clear`. It describes a collection whose size you can query and change, but it does not promise any position for each item. `ICollection<T>` needs C# 2.0 (.NET 2.0). This program adds two names through the interface, removes one, and then passes the collection to a method that reads it.

```csharp
ICollection<string> names = new List<string>();
names.Add("Ada");
names.Add("Lin");
Console.WriteLine(names.Count);

Console.WriteLine(names.Remove("Ada"));
Console.WriteLine(Describe(names));

static string Describe(ICollection<string> items)
{
    return $"{items.Count} item(s), first: {items.First()}";
}
```

**Expected output**

```text
2
True
1 item(s), first: Lin
```

### `IList<T>`

`IList<T>` extends `ICollection<T>` with an indexer and with `Insert`, `RemoveAt`, and `IndexOf`. Use it when callers need to address items by position. `IList<T>` needs C# 2.0 (.NET 2.0). This program inserts, removes, and replaces items through the interface.

```csharp
IList<int> items = new List<int> { 10, 20, 30 };
items.Insert(1, 15);
items.RemoveAt(3);
items[0] = 5;

Console.WriteLine(string.Join(", ", items));
Console.WriteLine(items.IndexOf(20));
```

**Expected output**

```text
5, 15, 20
2
```

### `IReadOnlyList<T>`

`IReadOnlyList<T>` gives indexed, read-only access to a list. It has `Count` and an indexer, and it has no `Add` or `Remove`. A read-only view does not stop the owner from changing the list, so the view shows the new items after the owner adds one. `IReadOnlyList<T>` needs .NET Framework 4.5 or later.

```csharp
var source = new List<string> { "a", "b", "c" };
IReadOnlyList<string> view = source;

Console.WriteLine(view.Count);
Console.WriteLine(view[1]);

source.Add("d");
Console.WriteLine(view.Count);
```

**Expected output**

```text
3
b
4
```

### `IAsyncEnumerable<T>`

`IAsyncEnumerable<T>` is a sequence whose items arrive asynchronously. An `async` iterator method returns `IAsyncEnumerable<T>`, and the caller reads it with `await foreach`. Async iterators need C# 8 (.NET Core 3.0). This program reads three values from an async iterator. The `await Task.Yield()` call stands in for real asynchronous work.

```csharp
await foreach (int value in ReadNumbersAsync(3))
{
    Console.WriteLine(value);
}

static async IAsyncEnumerable<int> ReadNumbersAsync(int count)
{
    for (int i = 1; i <= count; i++)
    {
        await Task.Yield();
        yield return i * 10;
    }
}
```

**Expected output**

```text
10
20
30
```

### Custom iterators

A custom iterator is a method that uses `yield return` to produce a sequence. A class that implements `IEnumerable<T>` can return an iterator from `GetEnumerator`, so `foreach` and LINQ work on the class. Each `foreach` loop starts a new iteration. `Countdown` below yields the numbers from its start value down to 1.

```csharp
using System.Collections;

var countdown = new Countdown(3);

foreach (int number in countdown)
{
    Console.WriteLine(number);
}

Console.WriteLine(string.Join(" ", countdown));

public class Countdown : IEnumerable<int>
{
    private readonly int _start;

    public Countdown(int start)
    {
        _start = start;
    }

    public IEnumerator<int> GetEnumerator()
    {
        for (int i = _start; i >= 1; i--)
        {
            yield return i;
        }
    }

    IEnumerator IEnumerable.GetEnumerator()
    {
        return GetEnumerator();
    }
}
```

**Expected output**

```text
3
2
1
3 2 1
```

### `yield return`

`yield return` makes a method produce one item at a time and pause after each item. The method body does not run until the caller starts to enumerate the sequence. `yield return` needs C# 2.0 (.NET 2.0). This program prints a message inside the iterator, so the output shows when each part of the method runs.

```csharp
var sequence = Numbers();
Console.WriteLine("before enumeration");

foreach (int number in sequence)
{
    Console.WriteLine($"got {number}");
}

static IEnumerable<int> Numbers()
{
    Console.WriteLine("iterator started");
    yield return 1;
    Console.WriteLine("between values");
    yield return 2;
}
```

**Expected output**

```text
before enumeration
iterator started
got 1
between values
got 2
```

### Equality comparers

An equality comparer decides whether two keys or items match. `IEqualityComparer<T>` has `Equals` and `GetHashCode` methods, and a hash-based collection such as `HashSet<T>` or `Dictionary<TKey,TValue>` uses it in place of the default comparison. `StringComparer.OrdinalIgnoreCase` is a built-in comparer for case-insensitive strings. This program uses that comparer for a set of names and a custom comparer for tickets that match on `Id` alone.

```csharp
var names = new HashSet<string>(StringComparer.OrdinalIgnoreCase) { "Ada" };
Console.WriteLine(names.Add("ADA"));
Console.WriteLine(names.Contains("ada"));

var tickets = new HashSet<Ticket>(new TicketIdComparer())
{
    new Ticket(1, "Login bug")
};
Console.WriteLine(tickets.Add(new Ticket(1, "Duplicate title")));
Console.WriteLine(tickets.Count);

public class Ticket
{
    public Ticket(int id, string title)
    {
        Id = id;
        Title = title;
    }

    public int Id { get; }
    public string Title { get; }
}

public class TicketIdComparer : IEqualityComparer<Ticket>
{
    public bool Equals(Ticket? x, Ticket? y)
    {
        return x?.Id == y?.Id;
    }

    public int GetHashCode(Ticket obj)
    {
        return obj.Id.GetHashCode();
    }
}
```

**Expected output**

```text
False
True
False
1
```

### Hashing algorithms

A hash function maps a value to an integer, and a hash-based collection uses that integer to choose a bucket. Two equal objects must return the same hash code. `GetHashCode` for strings and for records is randomized per process, so this example uses a fixed algorithm, the 32-bit FNV-1a hash, to print a stable value. The example also checks that two equal records produce the same hash code.

```csharp
Console.WriteLine(Fnv1a("abc"));

var first = new Key("user", 7);
var second = new Key("user", 7);
Console.WriteLine(first.GetHashCode() == second.GetHashCode());

static uint Fnv1a(string text)
{
    uint hash = 2166136261;
    foreach (char c in text)
    {
        hash ^= c;
        hash *= 16777619;
    }
    return hash;
}

public record Key(string Name, int Id);
```

**Expected output**

```text
440920331
True
```

### Collection performance analysis

Big-O notation describes how an operation's cost grows with the number of items. A linear search through a `List<T>` takes time proportional to the list length, while a `HashSet<T>` lookup takes roughly constant time. The example counts comparisons for a missing value, which makes the growth visible without timing noise. For wall-clock measurements, use BenchmarkDotNet as described in [High-Performance C#](10-high-performance-csharp.md).

```csharp
var small = Enumerable.Range(0, 1_000).ToList();
var large = Enumerable.Range(0, 10_000).ToList();

Console.WriteLine($"Missing value in 1000 items: {CountScan(small, -1)} comparisons");
Console.WriteLine($"Missing value in 10000 items: {CountScan(large, -1)} comparisons");

var set = new HashSet<int>(large);
Console.WriteLine($"HashSet lookup for -1 in 10000 items: {set.Contains(-1)}");

static int CountScan(IReadOnlyList<int> values, int target)
{
    int comparisons = 0;
    foreach (int value in values)
    {
        comparisons++;
        if (value == target)
        {
            break;
        }
    }
    return comparisons;
}
```

**Expected output**

```text
Missing value in 1000 items: 1000 comparisons
Missing value in 10000 items: 10000 comparisons
HashSet lookup for -1 in 10000 items: False
```

## Common pitfalls

- Removing items from a `List<T>` inside a `foreach` loop: the enumerator detects the change and throws `InvalidOperationException` with the message "Collection was modified". Collect the items to remove in a second list, then remove them after the loop, or call `RemoveAll`.
- Reading a missing key with the indexer: `dictionary[key]` throws `KeyNotFoundException`. Use `TryGetValue` when the key may be absent.
- Relying on the enumeration order of a `Dictionary<TKey,TValue>` or `HashSet<T>`: the order is not guaranteed, and it can change after removals or resizing. Sort the output with `OrderBy` or use `SortedDictionary<TKey,TValue>` when the order matters.
- Using a mutable object as a dictionary key: after the key changes, its hash code changes, so `ContainsKey` returns `false` for the key that the dictionary still stores. Use an immutable key type such as a record or a string.
- Overriding `Equals` without overriding `GetHashCode`: equal items get different hash codes, so they land in different buckets and the `HashSet<T>` stores duplicates. Override both methods, using the same fields for each.
- Calling `Contains` on a large `List<T>` inside a loop: the total cost grows with the product of the list length and the loop count. Put the items in a `HashSet<T>` before the loop.
- Enumerating an iterator method more than once: each `foreach` runs the method body again, so side effects repeat. Call `ToList()` or `ToArray()` once when the results are used several times.
- Using a concurrent collection for a compound operation: `ContainsKey` followed by `Add` is two calls, and another thread can change the collection between them. Use `TryAdd`, `GetOrAdd`, or `AddOrUpdate`, which perform the check and the update as one operation.
- Returning a mutable `List<T>` from a public property: callers can add or remove items and break the class's invariants. Return `IReadOnlyList<T>` or an immutable collection.
- Mixing up the order of `Queue<T>` and `Stack<T>`: a queue returns the oldest item, and a stack returns the newest. Check which order the algorithm needs before choosing the type.

## Mastery challenge

Implement your own generic dictionary and analyze its performance.
