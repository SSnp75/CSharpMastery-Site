# Advanced Type System

## Concept

C# separates value types from reference types. A value type holds its data directly, so assignment copies the whole value. A reference type holds a reference to an object on the managed heap, so assignment copies only the reference. The built-in data types, structs, and enums are value types. Classes, arrays, strings, and delegates are reference types.

Generics, delegates, events, and lambda expressions let one piece of code work with many types or let code pass behavior around as a value. Generic constraints, covariance, and contravariance tell the compiler which types a generic declaration accepts. Tuples, records, and pattern matching let you model and take apart data without writing a separate class for each shape.

The compiler checks most of these features before the program runs. Nullable reference type analysis flags where a `null` reference can reach code that expects a value. Operator overloading, user-defined conversions, and extension methods let your types take part in familiar syntax, including types you do not own.

Good use of the type system keeps the contract visible in the declaration. A method that names its generic constraint, returns a record, or marks a parameter as nullable tells the caller what it accepts without requiring the caller to read the method body.

## Syntax

```text
<access-modifier> delegate <return-type> <delegate-name>(<parameter-list>);
<access-modifier> event <delegate-type> <event-name>;
<return-type> <method-name><T>(<parameter-list>) where T : <generic-constraint>
<access-modifier> record <record-name>(<parameter-list>);
<access-modifier> static <return-type> operator <operator-symbol>(<parameter-list>);
```

Angle brackets mark parts you replace, except the `<T>` in a method declaration, which is written as shown. The `T` stands for a type parameter, and callers supply a type argument for it. A delegate declaration defines a new type, and an event needs a delegate type. A record declaration with a parameter list creates immutable properties and value-based equality. An operator declaration must be `public static`.

## Use cases

### Value types and reference types

Structs and enums are value types, and assignment copies their whole value. Classes, arrays, strings, and delegates are reference types, and assignment copies only the reference. This program copies a struct and a class, changes the copy, and prints both originals.

```csharp
var a = new Point { X = 1, Y = 2 };
var b = a;
b.X = 99;
Console.WriteLine($"a.X = {a.X}, b.X = {b.X}");

var c = new Box { Value = 1 };
var d = c;
d.Value = 99;
Console.WriteLine($"c.Value = {c.Value}, d.Value = {d.Value}");

public struct Point
{
    public int X;
    public int Y;
}

public class Box
{
    public int Value;
}
```

**Expected output**

```text
a.X = 1, b.X = 99
c.Value = 99, d.Value = 99
```

### Generics

A generic type or method declares one or more type parameters, such as `T`, and callers supply type arguments. Generics need C# 2.0 (.NET 2.0). The runtime creates specialized code for each value type argument, and all reference type arguments share one implementation. This `Holder<T>` class stores one value of any type, and the program uses it with `int` and `string`.

```csharp
var intHolder = new Holder<int>(41);
var textHolder = new Holder<string>("hello");

Console.WriteLine(intHolder.Get() + 1);
Console.WriteLine(textHolder.Get().ToUpperInvariant());

public class Holder<T>
{
    private readonly T _value;

    public Holder(T value)
    {
        _value = value;
    }

    public T Get() => _value;
}
```

**Expected output**

```text
42
HELLO
```

### Generic constraints

A generic constraint limits the type arguments that a type parameter accepts. The `where T : IComparable<T>` constraint lets the method call `CompareTo` on its arguments, and `where T : new()` lets it create a new instance. Constraints need C# 2.0 (.NET 2.0). A missing constraint produces a compile-time error, so the method body never receives a type that lacks the required members.

```csharp
Console.WriteLine(Largest(3, 9, 4));
Console.WriteLine(Largest("pear", "apple", "zebra"));
Console.WriteLine(Create<Item>().Name);

static T Largest<T>(T first, T second, T third) where T : IComparable<T>
{
    T max = first;
    if (second.CompareTo(max) > 0)
    {
        max = second;
    }
    if (third.CompareTo(max) > 0)
    {
        max = third;
    }
    return max;
}

static T Create<T>() where T : new()
{
    return new T();
}

public class Item
{
    public string Name { get; set; } = "default item";
}
```

**Expected output**

```text
9
zebra
default item
```

### Covariance and contravariance

The `out` modifier on a type parameter makes an interface covariant, so a more derived type argument converts to a less derived one. The `in` modifier makes a type parameter contravariant, so a less derived type argument converts to a more derived one. `IEnumerable<out T>` is covariant, and `Action<in T>` is contravariant. These rules need C# 4.0 (.NET Framework 4.0).

```csharp
IEnumerable<Dog> dogs = new List<Dog> { new Dog("Rex"), new Dog("Fido") };
IEnumerable<Animal> animals = dogs;
foreach (Animal animal in animals)
{
    Console.WriteLine(animal.Speak());
}

Action<Animal> feed = animal => Console.WriteLine($"Feeding {animal.Name}");
Action<Dog> feedDog = feed;
feedDog(new Dog("Bo"));

public class Animal
{
    public Animal(string name)
    {
        Name = name;
    }

    public string Name { get; }

    public virtual string Speak() => $"{Name} makes a sound";
}

public class Dog : Animal
{
    public Dog(string name) : base(name)
    {
    }

    public override string Speak() => $"{Name} barks";
}
```

**Expected output**

```text
Rex barks
Fido barks
Feeding Bo
```

### Delegates

A delegate is a type-safe reference to a method with a fixed signature. This program defines the `BinaryOperation` delegate type, assigns two methods that match its signature, and calls each one through a method that takes the delegate as a parameter. Delegates have been part of C# since version 1.0.

```csharp
Console.WriteLine(Run(Add, 6, 7));
Console.WriteLine(Run(Multiply, 6, 7));

static int Run(BinaryOperation operation, int left, int right)
{
    return operation(left, right);
}

static int Add(int left, int right) => left + right;

static int Multiply(int left, int right) => left * right;

public delegate int BinaryOperation(int left, int right);
```

**Expected output**

```text
13
42
```

### Multicast delegates

A delegate instance can hold several methods in an invocation list. Calling the delegate runs each method in the order that they were added. The `+` operator combines two delegates into one, and the `-=` operator removes a method from the list. Multicast delegates have been part of C# since version 1.0.

```csharp
Action<string> first = message => Console.WriteLine($"First: {message}");
Action<string> second = message => Console.WriteLine($"Second: {message}");

Action<string>? both = first + second;
both?.Invoke("start");

both -= second;
both?.Invoke("again");
```

**Expected output**

```text
First: start
Second: start
First: again
```

### Events

An `event` lets a class announce that something happened. Other code can subscribe and unsubscribe, but only the declaring class can raise the event. `EventHandler<TEventArgs>` is the standard delegate for events that send an event args object. This `StockTicker` raises `PriceChanged` each time a price changes, and the program subscribes with a lambda expression. Events have been part of C# since version 1.0.

```csharp
var ticker = new StockTicker();
ticker.PriceChanged += (sender, args) =>
    Console.WriteLine($"{args.Symbol}: {args.OldPrice} -> {args.NewPrice}");

ticker.SetPrice("MSFT", 410);
ticker.SetPrice("MSFT", 415);

public class PriceChangedEventArgs : EventArgs
{
    public PriceChangedEventArgs(string symbol, int oldPrice, int newPrice)
    {
        Symbol = symbol;
        OldPrice = oldPrice;
        NewPrice = newPrice;
    }

    public string Symbol { get; }
    public int OldPrice { get; }
    public int NewPrice { get; }
}

public class StockTicker
{
    private readonly Dictionary<string, int> _prices = new();

    public event EventHandler<PriceChangedEventArgs>? PriceChanged;

    public void SetPrice(string symbol, int price)
    {
        _prices.TryGetValue(symbol, out int oldPrice);
        _prices[symbol] = price;
        PriceChanged?.Invoke(this, new PriceChangedEventArgs(symbol, oldPrice, price));
    }
}
```

**Expected output**

```text
MSFT: 0 -> 410
MSFT: 410 -> 415
```

### Anonymous methods

An anonymous method uses the `delegate` keyword with a parameter list and a body, and it has no name. C# 2.0 (.NET 2.0) introduced anonymous methods. Lambda expressions replaced them in most new code, but older code still uses them. This program creates a `Func<int, int>` and a `Predicate<string>` from anonymous methods.

```csharp
Func<int, int> square = delegate (int x) { return x * x; };
Console.WriteLine(square(5));

Predicate<string> isLong = delegate (string text)
{
    return text.Length > 4;
};
Console.WriteLine(isLong("cat"));
Console.WriteLine(isLong("elephant"));
```

**Expected output**

```text
25
False
True
```

### Lambda expressions

A lambda expression uses `=>` to write a function inline. C# 3.0 (.NET Framework 3.5) introduced lambda expressions. A lambda assigned to a `Func<>` or `Action<>` variable takes its parameter types from that delegate type. A lambda passed to a method such as `Where` converts to the delegate type of that parameter.

```csharp
Func<int, int> doubleIt = x => x * 2;
Func<int, int, int> add = (a, b) => a + b;
Func<string> greeting = () => "hello";

Console.WriteLine(doubleIt(21));
Console.WriteLine(add(2, 3));
Console.WriteLine(greeting());

var words = new List<string> { "apple", "fig", "banana" };
var longWords = words.Where(word => word.Length > 3).ToList();
Console.WriteLine(string.Join(", ", longWords));
```

**Expected output**

```text
42
5
hello
apple, banana
```

### Tuples

A tuple groups several values without declaring a class. Tuple syntax needs C# 7.0 (.NET Core 2.0 or later). Tuple elements can have names, such as `Min` and `Max`, and a tuple can be deconstructed into separate variables. Tuple elements are mutable fields, so the program can change one element after the tuple is created.

```csharp
var result = MinMax(new[] { 4, 9, 1, 7 });
Console.WriteLine($"Min={result.Min}, Max={result.Max}");

var (name, age) = ("Ada", 36);
Console.WriteLine($"{name} is {age}");

(string Label, int Count) item = ("apples", 3);
item.Count += 1;
Console.WriteLine($"{item.Label}: {item.Count}");

static (int Min, int Max) MinMax(int[] values)
{
    return (values.Min(), values.Max());
}
```

**Expected output**

```text
Min=1, Max=9
Ada is 36
apples: 4
```

### Records and record structs

A `record` is a reference type with value-based equality, and a `with` expression copies it with some properties changed. Records need C# 9 (.NET 5). A `record struct` is the value type form, and it needs C# 10 (.NET 6). Both generate a `ToString` method that prints the property names and values.

```csharp
var first = new Person("Ada", 36);
var older = first with { Age = 37 };

Console.WriteLine(first);
Console.WriteLine(older);
Console.WriteLine(first == new Person("Ada", 36));
Console.WriteLine(first.Equals(older));

var point = new Point(3, 4);
Console.WriteLine(point);
Console.WriteLine(point == new Point(3, 4));

public record Person(string Name, int Age);

public record struct Point(int X, int Y);
```

**Expected output**

```text
Person { Name = Ada, Age = 36 }
Person { Name = Ada, Age = 37 }
True
False
Point { X = 3, Y = 4 }
True
```

### Pattern matching

Pattern matching tests the shape of a value and pulls out parts of it in one expression. Type patterns, `when` clauses, and `is` tests came in C# 7.0. The `switch` expression and property patterns came in C# 8 (.NET Core 3.0). This `Describe` method matches `null`, numbers, strings, a record struct, and an array in one switch expression.

```csharp
Console.WriteLine(Describe(null));
Console.WriteLine(Describe(-5));
Console.WriteLine(Describe(12));
Console.WriteLine(Describe(""));
Console.WriteLine(Describe("hi"));
Console.WriteLine(Describe(new Point(0, 0)));
Console.WriteLine(Describe(new Point(2, 7)));
Console.WriteLine(Describe(new[] { 4, 5, 6 }));

static string Describe(object? value) => value switch
{
    null => "nothing",
    int n when n < 0 => $"negative int {n}",
    int n => $"int {n}",
    string { Length: 0 } => "empty string",
    string s => $"string '{s}'",
    Point { X: 0, Y: 0 } => "origin",
    Point { X: var x, Y: var y } => $"point {x},{y}",
    int[] { Length: 3 } numbers => $"three numbers starting with {numbers[0]}",
    _ => "something else"
};

public record struct Point(int X, int Y);
```

**Expected output**

```text
nothing
negative int -5
int 12
empty string
string 'hi'
origin
point 2,7
three numbers starting with 4
```

### Discriminated-union-style modeling

C# has no discriminated union type. An abstract record with sealed derived records models a fixed set of cases, and a switch expression handles each case. This pattern needs C# 9 (.NET 5) for records and C# 8 (.NET Core 3.0) for switch expressions. The program models a parse result that is either a `Success` or a `Failure`.

```csharp
Console.WriteLine(Show(Parse("42")));
Console.WriteLine(Show(Parse("abc")));

static ParseResult Parse(string text)
{
    if (int.TryParse(text, out int number))
    {
        return new Success(number);
    }
    return new Failure($"'{text}' is not a number");
}

static string Show(ParseResult result) => result switch
{
    Success success => $"ok {success.Value}",
    Failure failure => $"error: {failure.Message}",
    _ => throw new InvalidOperationException("Unknown result type")
};

public abstract record ParseResult;

public sealed record Success(int Value) : ParseResult;

public sealed record Failure(string Message) : ParseResult;
```

**Expected output**

```text
ok 42
error: 'abc' is not a number
```

### Operator overloading

An operator method is a `public static` method named `operator` followed by an operator symbol. Operator overloading has been part of C# since version 1.0. C# 14 (.NET 10) also allows user-defined compound assignment operators, such as `+=`, to have their own implementation. This `Vector` record struct overloads `+` and `*`.

```csharp
var a = new Vector(1, 2);
var b = new Vector(3, 4);

Console.WriteLine(a + b);
Console.WriteLine(a * 3);
Console.WriteLine(a == new Vector(1, 2));

public readonly record struct Vector(int X, int Y)
{
    public static Vector operator +(Vector left, Vector right) =>
        new Vector(left.X + right.X, left.Y + right.Y);

    public static Vector operator *(Vector vector, int scalar) =>
        new Vector(vector.X * scalar, vector.Y * scalar);
}
```

**Expected output**

```text
Vector { X = 4, Y = 6 }
Vector { X = 3, Y = 6 }
True
```

### User-defined conversions

An `implicit operator` converts a value without a cast, so it should never throw or lose data. An `explicit operator` requires a cast, which signals that the conversion can fail or lose information. User-defined conversions have been part of C# since version 1.0. This example converts between Celsius and Fahrenheit, with the implicit conversion going from Celsius to Fahrenheit.

```csharp
Celsius roomTemp = new Celsius(25);
Fahrenheit converted = roomTemp;
Console.WriteLine($"{roomTemp.Degrees} C = {converted.Degrees} F");

Celsius back = (Celsius)new Fahrenheit(77);
Console.WriteLine(back.Degrees);

public readonly struct Celsius
{
    public Celsius(int degrees)
    {
        Degrees = degrees;
    }

    public int Degrees { get; }

    public static implicit operator Fahrenheit(Celsius celsius) =>
        new Fahrenheit(celsius.Degrees * 9 / 5 + 32);

    public static explicit operator Celsius(Fahrenheit fahrenheit) =>
        new Celsius((fahrenheit.Degrees - 32) * 5 / 9);
}

public readonly struct Fahrenheit
{
    public Fahrenheit(int degrees)
    {
        Degrees = degrees;
    }

    public int Degrees { get; }
}
```

**Expected output**

```text
25 C = 77 F
25
```

### Extension methods and extension members

An extension method adds a method to an existing type without changing its source code. Its first parameter uses the `this` modifier, and it lives in a non-generic static class. Extension methods came in C# 3.0 (.NET Framework 3.5). C# 14 (.NET 10) adds extension blocks, which declare extension members such as properties in the same kind of static class.

```csharp
Console.WriteLine("one two three".WordCount());
Console.WriteLine(new[] { 3, 8, 5 }.IsEmpty);

public static class StringExtensions
{
    public static int WordCount(this string text)
    {
        return text.Split(' ', StringSplitOptions.RemoveEmptyEntries).Length;
    }
}

public static class SequenceExtensions
{
    extension<T>(IEnumerable<T> source)
    {
        public bool IsEmpty => !source.Any();
    }
}
```

**Expected output**

```text
3
False
```

### Type inference

Type inference lets the compiler find a type from the value on the right side of a declaration. The `var` keyword came in C# 3.0 and infers a local variable's type. Target-typed `new` came in C# 9 (.NET 5) and infers the type of `new()` from the variable it initializes. Lambda parameter types and generic method type arguments are also inferred from usage.

```csharp
var count = 10;
var name = "Ada";
var pair = (Id: 7, Label: "seven");

List<int> scores = new();
scores.Add(count);
var doubled = scores.Select(score => score * 2);

Console.WriteLine(count.GetType().Name);
Console.WriteLine(name.GetType().Name);
Console.WriteLine(pair.Label);
foreach (var value in doubled)
{
    Console.WriteLine(value);
}
```

**Expected output**

```text
Int32
String
seven
20
```

### Nullable reference type analysis

The compiler tracks whether a reference can be `null`. A declaration such as `string?` allows `null`, and a plain `string` does not. Nullable reference type analysis needs C# 8 (.NET Core 3.0). New projects on .NET 6 and later enable it by default. Flow analysis narrows a `string?` to `string` after a `is not null` check, so the code after the check passes a non-null value.

Requires `<Nullable>enable</Nullable>` in the project file.
```csharp
string? nickname = FindNickname("Ada");
Console.WriteLine(nickname?.ToUpperInvariant() ?? "none");

string? other = FindNickname("Lin");
Console.WriteLine(other?.ToUpperInvariant() ?? "none");

if (nickname is not null)
{
    Console.WriteLine(Measure(nickname));
}

static string? FindNickname(string name) => name == "Ada" ? "Countess" : null;

static int Measure(string text) => text.Length;
```

**Expected output**

```text
COUNTESS
none
8
```

## Common pitfalls

- Copying a struct and expecting the original to change: the copy is independent, so changes to the copy do not reach the original. Pass the struct by `ref`, or use a class when callers must share one instance.
- Modifying a struct stored in a `List<T>` through its indexer: the compiler reports CS1612 because the indexer returns a copy. Read the item into a local variable, change the local, and assign it back with `list[index] = updated`.
- Raising an event with `Invoke` directly: the call throws `NullReferenceException` when no handler is subscribed. Use `EventName?.Invoke(...)`, which skips the call when the event is `null`.
- Subscribing to an event and never unsubscribing: the publisher keeps the subscriber alive, so the subscriber leaks memory and receives events it no longer needs. Call `-=` when the subscriber no longer needs events.
- Assuming every handler in a multicast delegate runs after one throws: an unhandled exception stops the invocation list, so later handlers do not run. Invoke each handler separately with `GetInvocationList` when every subscriber must run.
- Capturing a `for` loop variable in a lambda: every lambda sees the final value of the shared variable, so the output shows the same number for each call. Copy the value to a local variable inside the loop before creating the lambda.
- Using a record with a mutable collection property: equality compares the collection by reference, so two records with equal contents compare as unequal. Use an immutable collection type, or compare the contents in an override.
- Adding a `_` arm to a switch expression over a discriminated-union-style hierarchy: the compiler accepts a missing case without a warning when the wildcard arm is present. Remove the wildcard arm and read the compiler warning for missing cases, or throw in the wildcard arm as the example does.
- Declaring an implicit conversion that loses data or throws: callers do not see a cast, so the loss happens silently. Declare an `explicit operator` for any conversion that can fail or lose information.
- Declaring an extension method with the same name and signature as an instance method: the compiler always calls the instance method, so the extension method never runs. Rename the extension method or remove the duplicate.
- Using the null-forgiving operator `!` to silence a warning about a `null` value that can actually occur: the code throws `NullReferenceException` at run time. Check for `null` with `is null` or `is not null` and handle the `null` case.

## Mastery challenge

Build a reusable, strongly typed event-processing framework.
