# Delegates, Events, and Functional Programming

## Concept

A delegate is a type-safe reference to a method. A delegate value can be passed as an argument, stored in a field, or returned from a method, so code can pass behavior the same way it passes data. The built-in generic delegate types `Func<>`, `Action<>`, and `Predicate<>` cover most cases, and a lambda expression creates a delegate value in one line.

Functional programming uses these delegates as building blocks. A higher-order function takes or returns a function. A pure function returns the same output for the same input and changes nothing else, and immutable data never changes after creation. Function composition joins small functions into a larger one. When a lambda reads a local variable, the compiler stores that variable in a closure, so the variable lives as long as the delegate that uses it.

An event is a notification member declared with the `event` keyword. A publisher raises the event, and each subscriber attaches an event handler that the publisher calls. The observer pattern and Reactive Extensions (Rx) use the same idea of pushing values to subscribers. Rx adds operators that filter and transform a stream of values over time.

Functional error handling returns a failure as a value instead of throwing an exception. Railway-oriented programming chains these values so that the first failure skips the remaining steps and carries its error to the end of the chain.

## Syntax

```text
<access-modifier> delegate <return-type> <delegate-name>(<parameter-list>);
<access-modifier> event <delegate-type> <event-name>;
(<parameter-list>) => <expression-or-block>
Func<<input-type>, <result-type>>
```

A delegate declaration names a signature, and any method with a matching signature can be assigned to that delegate type. An `event` member restricts callers to `+=` and `-=` from outside the declaring type. A lambda expression converts to any delegate type whose parameters and return type match. `Func<>` takes up to 16 input types, and its last type argument is the return type. `Action<>` has the same inputs and returns nothing.

## Use cases

### `Func<>`

`Func<T1, ..., TResult>` is a delegate that takes inputs and returns a value. The last type argument is always the return type. Use `Func<>` when a caller needs a result back. `Func<>` is available in .NET Framework 3.5 and later.

```csharp
Func<int, int, int> add = (a, b) => a + b;
Func<int> fortyTwo = () => 42;
Func<string, int> length = text => text.Length;

Console.WriteLine(add(2, 3));
Console.WriteLine(fortyTwo());
Console.WriteLine(length("delegate"));
```

**Expected output**

```text
5
42
8
```

### `Action<>`

`Action<T1, ..., T16>` is a delegate that takes up to 16 inputs and returns `void`. Use `Action<>` for work that changes state or writes output and needs no result. `Action` with no type arguments takes no inputs.

```csharp
Action<string> greet = name => Console.WriteLine($"Hello, {name}");
Action<int, int> printSum = (a, b) => Console.WriteLine(a + b);

greet("Ana");
printSum(2, 3);
```

**Expected output**

```text
Hello, Ana
5
```

### `Predicate<>`

`Predicate<T>` is a delegate that takes one input and returns `bool`. The `List<T>` methods `FindAll`, `Exists`, and `RemoveAll` accept a `Predicate<T>`. LINQ uses `Func<T, bool>` instead, so a predicate for LINQ must use `Func<>`.

```csharp
var numbers = new List<int> { 1, 2, 3, 4 };
Predicate<int> isEven = n => n % 2 == 0;

Console.WriteLine(string.Join(", ", numbers.FindAll(isEven)));
Console.WriteLine(numbers.Exists(isEven));
Console.WriteLine(numbers.RemoveAll(isEven));
Console.WriteLine(string.Join(", ", numbers));
```

**Expected output**

```text
2, 4
True
2
1, 3
```

### Higher-order functions

A higher-order function takes a function as an input, returns a function, or both. `MakeMultiplier` returns a function, and `ApplyTwice` takes a function as its first argument. Together they show how behavior can be built and then passed around.

```csharp
static Func<int, int> MakeMultiplier(int factor) => x => x * factor;

static int ApplyTwice(Func<int, int> transform, int value) => transform(transform(value));

Console.WriteLine(ApplyTwice(MakeMultiplier(3), 2));
Console.WriteLine(ApplyTwice(x => x + 5, 1));
```

**Expected output**

```text
18
11
```

### Closures

A closure is a lambda expression or local function together with the variables it captures. The lambda in `MakeCounter` captures `count`, so each call to `MakeCounter` creates a separate `count` that lives as long as the returned delegate. Two counters made by separate calls keep separate state.

```csharp
static Func<int> MakeCounter()
{
    int count = 0;
    return () => ++count;
}

Func<int> first = MakeCounter();
Func<int> second = MakeCounter();

Console.WriteLine(first());
Console.WriteLine(first());
Console.WriteLine(second());
```

**Expected output**

```text
1
2
1
```

### Captured variables

A lambda captures a variable, not a copy of its value. A `for` loop declares one variable for the whole loop, so every lambda created in the loop sees the final value. A `foreach` loop declares a new variable for each iteration, so each lambda keeps its own value.

```csharp
var forActions = new List<Action>();
for (int i = 0; i < 3; i++)
{
    forActions.Add(() => Console.WriteLine($"for: {i}"));
}

var foreachActions = new List<Action>();
foreach (int j in new[] { 0, 1, 2 })
{
    foreachActions.Add(() => Console.WriteLine($"foreach: {j}"));
}

foreach (Action action in forActions)
{
    action();
}

foreach (Action action in foreachActions)
{
    action();
}
```

**Expected output**

```text
for: 3
for: 3
for: 3
foreach: 0
foreach: 1
foreach: 2
```

### Pure functions

A pure function returns a result that depends only on its inputs, and it has no side effects. `Square` is pure, so calling it twice with the same argument gives the same result. `AddToTotal` is impure because it changes `runningTotal`, so the same call gives a different result each time.

```csharp
static int Square(int x) => x * x;

int runningTotal = 0;
int AddToTotal(int amount)
{
    runningTotal += amount;
    return runningTotal;
}

Console.WriteLine(Square(4));
Console.WriteLine(Square(4));
Console.WriteLine(AddToTotal(5));
Console.WriteLine(AddToTotal(5));
```

**Expected output**

```text
16
16
5
10
```

### Immutability

An immutable value cannot change after creation, so a change produces a new value and leaves the original as it was. A positional `record` has `init`-only properties, and the `with` expression copies a record with some properties replaced. Records need C# 9 (.NET 5) or later.

```csharp
var original = new Settings("dark", 12);
var changed = original with { FontSize = 14 };

Console.WriteLine(original);
Console.WriteLine(changed);
Console.WriteLine(original == changed);
Console.WriteLine(original.FontSize);

public sealed record Settings(string Theme, int FontSize);
```

**Expected output**

```text
Settings { Theme = dark, FontSize = 12 }
Settings { Theme = dark, FontSize = 14 }
False
12
```

### Function composition

Function composition joins two functions so that the output of the first becomes the input of the second. This example defines an extension method `Then` that builds the composed function. Order matters: `addOne.Then(doubleIt)` adds one and then doubles, and `doubleIt.Then(addOne)` doubles and then adds one.

```csharp
Func<int, int> addOne = x => x + 1;
Func<int, int> doubleIt = x => x * 2;

Func<int, int> addThenDouble = addOne.Then(doubleIt);
Func<int, int> doubleThenAdd = doubleIt.Then(addOne);

Console.WriteLine(addThenDouble(5));
Console.WriteLine(doubleThenAdd(5));

public static class FunctionExtensions
{
    public static Func<TIn, TOut> Then<TIn, TMid, TOut>(this Func<TIn, TMid> first, Func<TMid, TOut> second)
    {
        return input => second(first(input));
    }
}
```

**Expected output**

```text
12
11
```

### Event-driven programming

An event lets a publisher notify subscribers without knowing who they are. `Product` declares `PriceChanged` with the `event` keyword, and it raises the event only when the price changes. The subscriber attaches a handler with `+=`. The event type `EventHandler<TEventArgs>` takes the sender and an `EventArgs` subclass.

```csharp
var product = new Product { Price = 10 };
product.PriceChanged += (sender, e) =>
{
    Console.WriteLine($"Price changed from {e.OldPrice} to {e.NewPrice}");
};

product.Price = 10;
product.Price = 12;

public sealed class PriceChangedEventArgs : EventArgs
{
    public PriceChangedEventArgs(int oldPrice, int newPrice)
    {
        OldPrice = oldPrice;
        NewPrice = newPrice;
    }

    public int OldPrice { get; }
    public int NewPrice { get; }
}

public sealed class Product
{
    private int _price;

    public event EventHandler<PriceChangedEventArgs>? PriceChanged;

    public int Price
    {
        get => _price;
        set
        {
            if (value == _price)
            {
                return;
            }

            int oldPrice = _price;
            _price = value;
            PriceChanged?.Invoke(this, new PriceChangedEventArgs(oldPrice, value));
        }
    }
}
```

**Expected output**

```text
Price changed from 10 to 12
```

### Observer pattern

The observer pattern connects a source to observers that it notifies. .NET defines this pattern with the `IObservable<T>` and `IObserver<T>` interfaces. `Sensor` publishes readings to each observer, and the `IDisposable` returned by `Subscribe` removes that observer when it is disposed.

```csharp
var sensor = new Sensor();

using (sensor.Subscribe(new ConsoleObserver("A")))
{
    sensor.Subscribe(new ConsoleObserver("B"));
    sensor.Publish(21);
}

sensor.Publish(22);

public sealed class Sensor : IObservable<int>
{
    private readonly List<IObserver<int>> _observers = new();

    public IDisposable Subscribe(IObserver<int> observer)
    {
        _observers.Add(observer);
        return new Subscription(() => _observers.Remove(observer));
    }

    public void Publish(int reading)
    {
        foreach (IObserver<int> observer in _observers.ToArray())
        {
            observer.OnNext(reading);
        }
    }
}

public sealed class Subscription : IDisposable
{
    private readonly Action _unsubscribe;

    public Subscription(Action unsubscribe)
    {
        _unsubscribe = unsubscribe;
    }

    public void Dispose()
    {
        _unsubscribe();
    }
}

public sealed class ConsoleObserver : IObserver<int>
{
    private readonly string _name;

    public ConsoleObserver(string name)
    {
        _name = name;
    }

    public void OnNext(int value) => Console.WriteLine($"{_name} got {value}");

    public void OnError(Exception error) => Console.WriteLine($"{_name} failed: {error.Message}");

    public void OnCompleted() => Console.WriteLine($"{_name} completed");
}
```

**Expected output**

```text
A got 21
B got 21
B got 22
```

### Reactive programming

Reactive programming treats values as a stream that is pushed to consumers as each value arrives. The consumer does not ask for the next value. This example pushes each reading through a chain of `Action<int>` delegates, and the filter stage passes on only the readings above 30.

```csharp
Action<int> display = value => Console.WriteLine($"reading {value}");
Action<int> onHighReading = value =>
{
    if (value > 30)
    {
        display(value);
    }
};

foreach (int reading in new[] { 25, 32, 41 })
{
    onHighReading(reading);
}
```

**Expected output**

```text
reading 32
reading 41
```

### Reactive Extensions (Rx)

Requires NuGet package `System.Reactive` version 7.0.0.

Reactive Extensions (Rx) provides `IObservable<T>` operators such as `Where`, `Select`, and `Subscribe`, which are LINQ-style methods for event streams. A `Subject<T>` accepts values with `OnNext` and forwards them to its subscribers. Dispose the subscription when a consumer stops listening.

```csharp
using System.Reactive.Linq;
using System.Reactive.Subjects;

var readings = new Subject<int>();

readings
    .Where(value => value > 30)
    .Select(value => $"Alert: {value} degrees")
    .Subscribe(message => Console.WriteLine(message));

readings.OnNext(25);
readings.OnNext(32);
readings.OnNext(41);
readings.OnCompleted();
```

**Expected output**

```text
Alert: 32 degrees
Alert: 41 degrees
```

### Functional error handling

Functional error handling returns a failure as a value. The `Result<T>` type has an `Ok` case that holds a value and an `Error` case that holds a message. The caller uses a `switch` expression to handle both cases, so the compiler does not hide the failure path. Records need C# 9 (.NET 5) or later.

```csharp
Result<int> Parse(string text) => int.TryParse(text, out int value)
    ? new Result<int>.Ok(value)
    : new Result<int>.Error($"'{text}' is not a number");

foreach (string input in new[] { "42", "abc" })
{
    string message = Parse(input) switch
    {
        Result<int>.Ok ok => $"value {ok.Value}",
        Result<int>.Error error => $"error: {error.Message}",
        _ => throw new InvalidOperationException("Unknown result type."),
    };
    Console.WriteLine(message);
}

public abstract record Result<T>
{
    public sealed record Ok(T Value) : Result<T>;

    public sealed record Error(string Message) : Result<T>;
}
```

**Expected output**

```text
value 42
error: 'abc' is not a number
```

### Railway-oriented programming

Railway-oriented programming chains steps that each return a `Result<T>`. The `Bind` method runs the next step only when the current result is `Ok`, and it passes an `Error` along unchanged. The chain reads as one path, and a failure at any step skips the rest of the path.

```csharp
Result<int> Parse(string text) => int.TryParse(text, out int value)
    ? new Result<int>.Ok(value)
    : new Result<int>.Error($"'{text}' is not a number");

Result<int> RequirePositive(int value) => value > 0
    ? new Result<int>.Ok(value)
    : new Result<int>.Error("must be positive");

Result<int> Half(int value) => value % 2 == 0
    ? new Result<int>.Ok(value / 2)
    : new Result<int>.Error("must be even");

foreach (string input in new[] { "8", "-4", "7", "x" })
{
    Result<int> outcome = Parse(input).Bind(RequirePositive).Bind(Half);
    Console.WriteLine(outcome switch
    {
        Result<int>.Ok ok => $"value {ok.Value}",
        Result<int>.Error error => $"error: {error.Message}",
        _ => throw new InvalidOperationException("Unknown result type."),
    });
}

public static class ResultExtensions
{
    public static Result<TOut> Bind<TIn, TOut>(this Result<TIn> result, Func<TIn, Result<TOut>> next) => result switch
    {
        Result<TIn>.Ok ok => next(ok.Value),
        Result<TIn>.Error error => new Result<TOut>.Error(error.Message),
        _ => throw new InvalidOperationException("Unknown result type."),
    };
}

public abstract record Result<T>
{
    public sealed record Ok(T Value) : Result<T>;

    public sealed record Error(string Message) : Result<T>;
}
```

**Expected output**

```text
value 4
error: must be positive
error: must be even
error: 'x' is not a number
```

## Common pitfalls

- Capturing a `for` loop variable in a lambda. Every delegate sees the final value of the variable, so all callbacks print the same number. Fix: copy the value to a local variable inside the loop body, or use a `foreach` loop, which declares a new variable for each iteration.
- Raising an event with no subscribers. The `Invoke` call on a null delegate throws `NullReferenceException`. Fix: call `PriceChanged?.Invoke(...)`, as the `Product` example does.
- Forgetting to unsubscribe from an event. The publisher keeps a reference to the subscriber, so the subscriber stays in memory and its handler keeps running. Fix: remove the handler with `-=`, or dispose the subscription when the subscriber no longer needs events.
- Passing a `Predicate<T>` to a LINQ operator. LINQ expects `Func<T, bool>`, and the compiler rejects the conversion. Fix: declare the predicate as `Func<T, bool>`, or wrap it in a lambda such as `x => predicate(x)`.
- Treating a function that reads `DateTime.Now`, a static field, or `Console` as pure. The same argument then gives different results on different calls. Fix: pass the time, configuration, or state in as a parameter.
- Assuming `with` makes a record deeply immutable. The `with` expression copies only the top-level properties, so a `List<T>` property is shared by the original and the copy. Fix: store an immutable collection type, such as `ImmutableList<T>`, in the record.
- Keeping a closure alive without need. A long-lived delegate keeps every variable it captured alive, including large objects. Fix: capture only the values the delegate uses, or copy them into a small object.
- Discarding the `IDisposable` returned by an Rx `Subscribe` call. The subscription continues to deliver values after you expect it to stop. Fix: store the returned subscription and call `Dispose` when the consumer stops.
- Using `default` as a `Result<T>` value. `default` is `null` for a record, and a `switch` on `null` reaches the discard arm and throws. Fix: create results only with the `Ok` or `Error` constructors.
- Throwing an exception inside a railway step. The exception skips the `Bind` chain and reaches the caller as a crash. Fix: catch the exception inside the step and return an `Error` value.

## Mastery challenge

Implement a reactive notification system.
