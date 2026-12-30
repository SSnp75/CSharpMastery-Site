# LINQ Mastery

## Concept

Language Integrated Query (LINQ) gives one set of query operators for many kinds of data. The same operators work on in-memory collections, on databases through Entity Framework Core, and on other sources that supply a provider. The operators are static extension methods. `Enumerable` supplies them for `IEnumerable<T>`, and `Queryable` supplies them for `IQueryable<T>`.

Query syntax is a shorter way to write the same operators. A query that starts with `from` and ends with `select` or `group` compiles into method calls such as `Where`, `OrderBy`, and `Select`. Both forms produce the same result, so you can choose the form that reads better for the query at hand.

Most LINQ operators defer their work. Building a query stores the steps, and the source runs only when you enumerate the result with `foreach`, `ToList`, or a similar call. The results can change between enumerations if the source changes, so the timing of enumeration matters as much as the query text.

`IEnumerable<T>` runs the operators in your process with delegates. `IQueryable<T>` passes the query to a provider as an expression tree, and the provider can translate it to SQL or another language. Choose the interface by where the data lives, then keep each stage of the query in the same form until you need the final results.

## Syntax

```text
from <range-variable> in <source>
[join <inner-variable> in <inner-source> on <outer-key> equals <inner-key> [into <group-name>]]
[where <condition>]
[orderby <key> [ascending | descending]]
select <projection>

<source>.<operator>(<lambda-expression>)
```

The query ends with a `select` clause or a `group <element> by <key>` clause. The `where` clause filters items, and `select` produces each output item. The `into` clause in a join stores the matching items in a group, so the query performs a group join. Query syntax and method syntax compile to the same operator calls. Examples on this page use top-level statements, which need C# 9 (.NET 5) or later.

## Use cases

### LINQ architecture

LINQ operators are methods on `Enumerable` and `Queryable`. The compiler turns query syntax into calls to these methods, and each method takes a delegate or an expression tree that describes one step. This example calls the operators directly, which shows the architecture that query syntax hides.

```csharp
int[] numbers = { 1, 2, 3, 4, 5, 6 };

IEnumerable<int> evens = Enumerable.Where(numbers, n => n % 2 == 0);
IEnumerable<int> squares = Enumerable.Select(evens, n => n * n);

Console.WriteLine(string.Join(", ", squares));
```

**Expected output**

```text
4, 16, 36
```

### Query syntax vs. method syntax

Query syntax and method syntax produce the same results. Query syntax reads like a sentence, and method syntax chains operators with dots. Both forms need `System.Linq`, which is in the implicit usings of a console project. The compiler translates the query syntax to method calls at compile time.

```csharp
string[] words = { "pear", "apple", "fig", "banana" };

var querySyntax = from w in words
                  where w.Length > 3
                  orderby w
                  select w.ToUpper();

var methodSyntax = words
    .Where(w => w.Length > 3)
    .OrderBy(w => w)
    .Select(w => w.ToUpper());

Console.WriteLine(string.Join(", ", querySyntax));
Console.WriteLine(string.Join(", ", methodSyntax));
```

**Expected output**

```text
APPLE, BANANA, PEAR
APPLE, BANANA, PEAR
```

### Filtering and projection

`Where` keeps the items that match a condition. `Select` projects each kept item into a new shape, and the new shape can be an anonymous type. Filtering before projecting keeps the projection work limited to the items that pass the filter. Anonymous types need C# 3.0 (.NET Framework 3.5).

```csharp
var people = new[]
{
    new { Name = "Ana", Age = 34 },
    new { Name = "Ben", Age = 17 },
    new { Name = "Cy", Age = 52 },
};

var adults = people
    .Where(p => p.Age >= 18)
    .Select(p => new { p.Name, Decade = p.Age / 10 * 10 });

foreach (var adult in adults)
{
    Console.WriteLine($"{adult.Name} {adult.Decade}");
}
```

**Expected output**

```text
Ana 30
Cy 50
```

### Sorting and grouping

`OrderBy` and `OrderByDescending` sort by a key, and `ThenBy` adds a second key for items with equal first keys. `GroupBy` returns one `IGrouping<TKey, TElement>` for each distinct key, and each group exposes its `Key` and its items. Named tuples need C# 7.0 (.NET Core 2.0 or later).

```csharp
var books = new[]
{
    (Title: "Dune", Genre: "SciFi", Year: 1965),
    (Title: "Emma", Genre: "Classic", Year: 1815),
    (Title: "Neuromancer", Genre: "SciFi", Year: 1984),
    (Title: "Persuasion", Genre: "Classic", Year: 1817),
};

var byYear = books.OrderByDescending(b => b.Year).ThenBy(b => b.Title);
foreach (var book in byYear)
{
    Console.WriteLine($"{book.Year} {book.Title}");
}

var groups = books.GroupBy(b => b.Genre).OrderBy(g => g.Key);
foreach (var group in groups)
{
    Console.WriteLine($"{group.Key}: {string.Join(", ", group.Select(b => b.Title))}");
}
```

**Expected output**

```text
1984 Neuromancer
1965 Dune
1817 Persuasion
1815 Emma
Classic: Emma, Persuasion
SciFi: Dune, Neuromancer
```

### Joins and group joins

`Join` pairs each outer item with each matching inner item, so an outer item with no match disappears from the result. `GroupJoin` returns each outer item with the collection of its matches, so an outer item with no match still appears with an empty group. The query syntax `join ... into` produces a group join.

```csharp
var customers = new[] { (Id: 1, Name: "Ana"), (Id: 2, Name: "Ben"), (Id: 3, Name: "Cy") };
var orders = new[] { (CustomerId: 1, Total: 25), (CustomerId: 1, Total: 40), (CustomerId: 3, Total: 15) };

var pairs = customers.Join(orders, c => c.Id, o => o.CustomerId, (c, o) => $"{c.Name} {o.Total}");
Console.WriteLine(string.Join("; ", pairs));

var groupedByMethod = customers.GroupJoin(orders, c => c.Id, o => o.CustomerId,
    (c, matches) => $"{c.Name}: {matches.Count()} orders");
foreach (string line in groupedByMethod)
{
    Console.WriteLine(line);
}

var groupedByQuery = from c in customers
                     join o in orders on c.Id equals o.CustomerId into customerOrders
                     select $"{c.Name} has {customerOrders.Count()} orders";
foreach (string line in groupedByQuery)
{
    Console.WriteLine(line);
}
```

**Expected output**

```text
Ana 25; Ana 40; Cy 15
Ana: 2 orders
Ben: 0 orders
Cy: 1 orders
Ana has 2 orders
Ben has 0 orders
Cy has 1 orders
```

### Aggregation

Aggregation operators reduce a sequence to one value. `Count`, `Sum`, `Min`, `Max`, and `Average` cover common cases, and `Aggregate` applies any function across the items with a seed value. `Average` returns a `double`, so this example formats it with `CultureInfo.InvariantCulture`.

```csharp
using System.Globalization;

int[] values = { 4, 8, 15, 16, 23, 42 };

Console.WriteLine($"Count: {values.Count()}");
Console.WriteLine($"Sum: {values.Sum()}");
Console.WriteLine($"Min: {values.Min()}");
Console.WriteLine($"Max: {values.Max()}");
Console.WriteLine($"Average: {values.Average().ToString(CultureInfo.InvariantCulture)}");
Console.WriteLine($"Product: {values.Aggregate(1, (total, value) => total * value)}");
```

**Expected output**

```text
Count: 6
Sum: 108
Min: 4
Max: 42
Average: 18
Product: 7418880
```

### Deferred execution

A query that uses `Where`, `Select`, or `OrderBy` stores its steps and reads the source only when you enumerate it. In this example, the query is built before a new item is added, and the new item appears in the output because enumeration happens after the change. Deferred execution applies to any source that is read during enumeration, including arrays and lists.

```csharp
var numbers = new List<int> { 1, 2, 3 };
IEnumerable<int> query = numbers.Where(n => n > 1);

numbers.Add(10);

Console.WriteLine(string.Join(", ", query));
```

**Expected output**

```text
2, 3, 10
```

### Immediate execution

Operators such as `ToList`, `ToArray`, `Count`, `Sum`, and `First` run the query at once and return a value that does not change when the source changes. In this example, `ToList` copies the filtered items, so the later `Add` does not affect the copy. The final `Count` runs the query again on the current list.

```csharp
var numbers = new List<int> { 1, 2, 3 };
List<int> snapshot = numbers.Where(n => n > 1).ToList();

numbers.Add(10);

Console.WriteLine(string.Join(", ", snapshot));
Console.WriteLine(numbers.Count(n => n > 1));
```

**Expected output**

```text
2, 3
3
```

### Lazy evaluation

Lazy evaluation postpones work until a value is needed. Operators that stop early, such as `Take`, read only as many source items as they need. This example uses an infinite iterator, and `Take(2)` stops the enumeration after two even numbers, so the program ends.

```csharp
IEnumerable<int> Numbers()
{
    for (int i = 1; ; i++)
    {
        Console.WriteLine($"produce {i}");
        yield return i;
    }
}

IEnumerable<int> firstEvens = Numbers().Where(n => n % 2 == 0).Take(2);
Console.WriteLine("query built");

foreach (int n in firstEvens)
{
    Console.WriteLine($"consume {n}");
}
```

**Expected output**

```text
query built
produce 1
produce 2
consume 2
produce 3
produce 4
consume 4
```

### IEnumerable vs. IQueryable

`IEnumerable<T>` runs each operator as a delegate in your process. `IQueryable<T>` stores an expression tree in its `Expression` property, and a provider such as Entity Framework Core reads that tree to build a query for another system. This example uses `AsQueryable` to show the stored expression. The in-memory `AsQueryable` provider still runs the query in your process.

```csharp
using System.Linq.Expressions;

int[] data = { 5, 12, 7, 20 };

IEnumerable<int> asEnumerable = data.Where(n => n > 6);
IQueryable<int> asQueryable = data.AsQueryable().Where(n => n > 6);

Console.WriteLine(string.Join(", ", asEnumerable));
Console.WriteLine(string.Join(", ", asQueryable));
Console.WriteLine(asQueryable.Expression.NodeType);
Console.WriteLine(asQueryable.Expression is MethodCallExpression);
```

**Expected output**

```text
12, 7, 20
12, 7, 20
Call
True
```

### Expression trees

An expression tree is an object model of a lambda expression. `Expression<TDelegate>` stores the lambda as data that you can inspect, and `Compile` turns it into a delegate that runs. Providers use expression trees to translate queries, and tools use them to inspect code. Expression trees need C# 3.0 (.NET Framework 3.5).

```csharp
using System.Linq.Expressions;

Expression<Func<int, bool>> isEven = n => n % 2 == 0;

Console.WriteLine(isEven.Body.NodeType);
Console.WriteLine(isEven);

Func<int, bool> compiled = isEven.Compile();
Console.WriteLine(compiled(4));
Console.WriteLine(compiled(7));
```

**Expected output**

```text
Equal
n => ((n % 2) == 0)
True
False
```

### Custom LINQ operators

A custom LINQ operator is an extension method that takes `IEnumerable<T>` and returns `IEnumerable<T>`. Writing it with `yield return` keeps it deferred, so it fits the same pipeline as the built-in operators. This example adds `EveryNth`, which keeps the items at indexes 0, 3, 6, and so on.

```csharp
int[] numbers = { 10, 11, 12, 13, 14, 15, 16 };

foreach (int n in numbers.EveryNth(3))
{
    Console.WriteLine(n);
}

public static class SequenceExtensions
{
    public static IEnumerable<T> EveryNth<T>(this IEnumerable<T> source, int step)
    {
        ArgumentNullException.ThrowIfNull(source);
        ArgumentOutOfRangeException.ThrowIfLessThan(step, 1);

        return EveryNthIterator(source, step);
    }

    private static IEnumerable<T> EveryNthIterator<T>(IEnumerable<T> source, int step)
    {
        int index = 0;
        foreach (T item in source)
        {
            if (index % step == 0)
            {
                yield return item;
            }

            index++;
        }
    }
}
```

**Expected output**

```text
10
13
16
```

### LINQ performance

Each enumeration of a deferred query runs the source and the predicate again. Calling `ToList` once stores the results, and later reads use the stored list. This example counts predicate calls to show the difference. The counts are the same on every run because the source is a fixed array.

```csharp
int predicateCalls = 0;
int[] numbers = Enumerable.Range(1, 5).ToArray();
IEnumerable<int> query = numbers.Where(n =>
{
    predicateCalls++;
    return n > 2;
});

int count = query.Count();
int sum = query.Sum();
Console.WriteLine($"Without ToList: {predicateCalls} predicate calls, count {count}, sum {sum}");

predicateCalls = 0;
List<int> cached = numbers.Where(n =>
{
    predicateCalls++;
    return n > 2;
}).ToList();

Console.WriteLine($"With ToList: {predicateCalls} predicate calls, count {cached.Count}, sum {cached.Sum()}");
```

**Expected output**

```text
Without ToList: 10 predicate calls, count 3, sum 12
With ToList: 5 predicate calls, count 3, sum 12
```

### Query optimization

Operators that stop at the first match, such as `Any` and `First`, read only as many items as they need. `Count() > 0` reads the entire sequence before it answers. This example counts predicate calls for `Any` and for `Count`, so the difference is visible in the output.

```csharp
int evaluated = 0;
int[] numbers = { 1, 2, 3, 4, 5, 6 };

bool anyBig = numbers.Where(n =>
{
    evaluated++;
    return n > 2;
}).Any();
Console.WriteLine($"Any: {anyBig}, evaluated {evaluated}");

evaluated = 0;
bool countBig = numbers.Where(n =>
{
    evaluated++;
    return n > 2;
}).Count() > 0;
Console.WriteLine($"Count: {countBig}, evaluated {evaluated}");
```

**Expected output**

```text
Any: True, evaluated 3
Count: True, evaluated 6
```

### LINQ with Entity Framework Core

When an `IQueryable<T>` comes from a `DbSet<T>`, Entity Framework Core translates the query to SQL when you enumerate it. `ToQueryString` returns the SQL text without running the query. This example uses an in-memory SQLite database, so it needs no server. EF Core 10 runs on .NET 10.

Requires NuGet packages `Microsoft.EntityFrameworkCore.Sqlite` version 10.0.7 and `SQLitePCLRaw.lib.e_sqlite3` version 2.1.14.
```csharp
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;

using SqliteConnection connection = new SqliteConnection("Data Source=:memory:");
connection.Open();

var options = new DbContextOptionsBuilder<ShopContext>()
    .UseSqlite(connection)
    .Options;

using (var seed = new ShopContext(options))
{
    seed.Database.EnsureCreated();
    seed.Products.AddRange(
        new Product { Id = 1, Name = "Pen", Price = 3 },
        new Product { Id = 2, Name = "Desk", Price = 120 },
        new Product { Id = 3, Name = "Lamp", Price = 25 });
    seed.SaveChanges();
}

using var db = new ShopContext(options);
IQueryable<string> query = db.Products
    .Where(p => p.Price > 10)
    .OrderBy(p => p.Name)
    .Select(p => p.Name);

Console.WriteLine(query.ToQueryString());

foreach (string name in query)
{
    Console.WriteLine(name);
}

public sealed class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
    public int Price { get; set; }
}

public sealed class ShopContext : DbContext
{
    public ShopContext(DbContextOptions<ShopContext> options) : base(options)
    {
    }

    public DbSet<Product> Products => Set<Product>();
}
```

**Expected output**

```text
SELECT "p"."Name"
FROM "Products" AS "p"
WHERE "p"."Price" > 10
ORDER BY "p"."Name"
Desk
Lamp
```

## Common pitfalls

- Enumerating a deferred query after the source changed. The results reflect the source at enumeration time, not at query construction. Fix: call `ToList` or `ToArray` when you need a fixed result.
- Enumerating the same deferred query several times. Each enumeration reruns the source and the predicates, so the cost repeats and side effects run again. Fix: store the result once with `ToList` and reuse the list.
- Calling `First` on an empty sequence. It throws `InvalidOperationException`. Fix: call `Any()` before `First()`, or call `FirstOrDefault` and test the result for `default` only when `default` cannot be a valid element.
- Calling `Count() > 0` to test for any items. The query reads the whole sequence before it answers. Fix: call `Any()`, which stops at the first item.
- Sorting strings with `OrderBy` and no comparer. The default comparer uses the current culture, so the order can differ between machines. Fix: pass `StringComparer.Ordinal` when you need a stable order for codes or keys.
- Calling `AsEnumerable` before a filter on an `IQueryable<T>` from Entity Framework Core. The filter then runs in memory after every row loads from the database. Fix: keep the filter and projection in the `IQueryable<T>` stage, and call `AsEnumerable` only after the database work is done.
- Calling a C# method inside a lambda that a provider must translate. Entity Framework Core cannot translate an arbitrary method, and it throws an exception or evaluates the call on the client. Fix: use operators and members that the provider supports, or compute the value before the query and capture it in a variable.
- Validating arguments inside an iterator method. The body of a method with `yield return` runs on the first `MoveNext`, so an `ArgumentNullException` appears late, during enumeration. Fix: validate in a normal method that returns the result of a private iterator method, as the `EveryNth` example does.

## Mastery challenge

Build a custom LINQ provider for a simple data source.
