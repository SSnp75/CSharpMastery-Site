# Reflection and Metaprogramming

## Concept

Reflection lets code read the metadata of a running program. It lists types and members, reads attributes, and invokes methods that the code did not name at compile time. Reflection is flexible, but each call is slower than a direct call because the runtime must look up the member and check its arguments. Cache the `MethodInfo` or a delegate built from it when the same member is used many times.

Expression trees and code generation produce new behavior at run time. An expression tree stores a lambda as data, so a library can inspect it, for example to translate it to SQL. `Compile` turns that data into a delegate. `DynamicMethod` and `Reflection.Emit` write Common Intermediate Language (CIL) directly and return a callable method or type. The `dynamic` keyword and the Dynamic Language Runtime (DLR) defer member binding until run time.

Some of these techniques depend on the runtime having the code available. A trimmed or Native AOT build removes code that static analysis cannot prove is used, so reflection by name can fail after publishing. Annotate the members that reflection reads, or use source generators that create the same code at compile time.

Plugin systems and dependency injection containers combine these tools. They find types by contract, read constructor parameters, and create objects without the host referring to the implementations at compile time.

## Syntax

```text
[<attribute-name>(<positional-arguments>, <named-property> = <value>)]
Type <variable-name> = typeof(<type-name>);
object? <variable-name> = <method-info>.Invoke(<instance-or-null>, new object[] { <arguments> });
Expression<<delegate-type>> <variable-name> = (<parameters>) => <expression>;
dynamic <variable-name> = <expression>;
```

An attribute class name ends in `Attribute`, but code applies the attribute without that suffix. `Invoke` returns `object?`, so the caller casts the result to the expected type. An expression tree is data, and `Compile` turns it into a delegate. Member access on a `dynamic` value is bound at run time, so a wrong member name is an error at run time, not compile time.

## Use cases

### Reflection API

The `System.Reflection` namespace lists the members of a type and reads or sets their values at run time. `GetProperties` takes binding flags that choose public or private members and instance or static members. This example lists the public instance properties of `Person` in name order, so the output does not depend on the order in which the runtime returns members.

```csharp
using System.Reflection;

foreach (PropertyInfo property in typeof(Person).GetProperties(BindingFlags.Public | BindingFlags.Instance).OrderBy(p => p.Name))
{
    Console.WriteLine($"{property.Name}: {property.PropertyType.Name}");
}

class Person
{
    public string Name { get; set; } = "";

    public int Age { get; set; }

    private string Secret { get; set; } = "hidden";
}
```

**Expected output**

```text
Age: Int32
Name: String
```

### Runtime type inspection

`GetType` returns the runtime type of an object, which can be more derived than the variable's declared type. For a generic type, `Name` includes the arity suffix, so `List<int>` appears as `List`1`. `GetGenericArguments` returns the type arguments. `Nullable.GetUnderlyingType` returns the value type inside a nullable value type.

```csharp
object item = new List<int> { 1, 2, 3 };
Type runtimeType = item.GetType();

Console.WriteLine($"Runtime type: {runtimeType.Name}");
Console.WriteLine($"Generic arguments: {string.Join(", ", runtimeType.GetGenericArguments().Select(t => t.Name))}");
Console.WriteLine($"Underlying type of int?: {Nullable.GetUnderlyingType(typeof(int?))!.Name}");
```

**Expected output**

```text
Runtime type: List`1
Generic arguments: Int32
Underlying type of int?: Int32
```

### Custom attributes

An attribute attaches metadata to a type, member, or parameter. Declare an attribute by deriving from `Attribute`, and use `AttributeUsage` to set the targets where it may appear. This example uses a primary constructor, which requires C# 12 (.NET 8). The attribute stores a column name, and `GetCustomAttribute<T>` reads it back.

```csharp
using System.Reflection;

PropertyInfo name = typeof(Customer).GetProperty("Name")!;
ColumnAttribute column = name.GetCustomAttribute<ColumnAttribute>()!;
Console.WriteLine($"Column for Name: {column.Name}");

[AttributeUsage(AttributeTargets.Property, AllowMultiple = false)]
sealed class ColumnAttribute(string name) : Attribute
{
    public string Name { get; } = name;
}

class Customer
{
    [Column("cust_name")]
    public string Name { get; set; } = "";

    public int Age { get; set; }
}
```

**Expected output**

```text
Column for Name: cust_name
```

### Attribute processing

An attribute does nothing until code reads it. A mapper reads each property's `ColumnAttribute` and falls back to the property name when the attribute is absent. Object-relational mappers and serializers use this pattern to map names between types and external formats.

```csharp
using System.Reflection;

foreach (PropertyInfo property in typeof(Customer).GetProperties().OrderBy(p => p.Name))
{
    string column = property.GetCustomAttribute<ColumnAttribute>()?.Name ?? property.Name;
    Console.WriteLine($"{property.Name} -> {column}");
}

[AttributeUsage(AttributeTargets.Property)]
sealed class ColumnAttribute(string name) : Attribute
{
    public string Name { get; } = name;
}

class Customer
{
    [Column("cust_name")]
    public string Name { get; set; } = "";

    public int Age { get; set; }
}
```

**Expected output**

```text
Age -> Age
Name -> cust_name
```

### Dynamic invocation

`MethodInfo.Invoke` calls a method that the program selected by name at run time. Pass the target object, or `null` for a static method, and an array of arguments. The runtime boxes value type arguments. An exception thrown by the invoked method arrives wrapped in `TargetInvocationException`, and the original exception is in `InnerException`.

```csharp
using System.Reflection;

MethodInfo add = typeof(Calculator).GetMethod("Add")!;
object? sum = add.Invoke(new Calculator(), new object[] { 2, 3 });
Console.WriteLine($"Sum: {sum}");
Console.WriteLine($"Type of result: {sum!.GetType().Name}");

MethodInfo divide = typeof(Calculator).GetMethod("Divide")!;
try
{
    divide.Invoke(new Calculator(), new object[] { 1, 0 });
}
catch (TargetInvocationException ex)
{
    Console.WriteLine($"Wrapped: {ex.InnerException!.GetType().Name}");
}

class Calculator
{
    public int Add(int a, int b) => a + b;

    public int Divide(int a, int b) => a / b;
}
```

**Expected output**

```text
Sum: 5
Type of result: Int32
Wrapped: DivideByZeroException
```

### Generic type construction

`MakeGenericType` builds a closed generic type from an open generic type definition, such as `List<>`, at run time. `Activator.CreateInstance` then creates an instance of it. `MakeGenericType` throws `ArgumentException` when the type argument does not satisfy the generic constraints of the definition.

```csharp
Type listType = typeof(List<>).MakeGenericType(typeof(int));
object list = Activator.CreateInstance(listType)!;
listType.GetMethod("Add")!.Invoke(list, new object[] { 7 });

Console.WriteLine($"Type: {listType.Name} of {listType.GetGenericArguments()[0].Name}");
Console.WriteLine($"Count: {listType.GetProperty("Count")!.GetValue(list)}");
```

**Expected output**

```text
Type: List`1 of Int32
Count: 1
```

### Expression trees

An `Expression<TDelegate>` stores a lambda as a tree of objects rather than as compiled code. Each node has a type, such as `Add`, and child nodes. LINQ providers such as Entity Framework Core read this tree and translate it into another form, such as SQL. This example prints the tree and inspects its body and parameters.

```csharp
using System.Linq.Expressions;

Expression<Func<int, int, int>> add = (a, b) => a + b;

Console.WriteLine($"Tree: {add}");
Console.WriteLine($"Body node: {add.Body.NodeType}");
Console.WriteLine($"Parameters: {add.Parameters.Count}");
```

**Expected output**

```text
Tree: (a, b) => (a + b)
Body node: Add
Parameters: 2
```

### Expression compilation

`Compile` turns an expression tree into a delegate that runs as compiled code. The example compiles a lambda written in C#, then builds a tree by hand with `Expression.Parameter`, `Expression.Multiply`, and `Expression.Lambda`, and compiles that tree too. Compiling is expensive, so compile each tree once and reuse the delegate.

```csharp
using System.Linq.Expressions;

Expression<Func<int, int, int>> add = (a, b) => a + b;
Func<int, int, int> compiledAdd = add.Compile();
Console.WriteLine($"compiled add(2, 3) = {compiledAdd(2, 3)}");

ParameterExpression x = Expression.Parameter(typeof(int), "x");
Expression body = Expression.Multiply(x, Expression.Constant(3));
Func<int, int> triple = Expression.Lambda<Func<int, int>>(body, x).Compile();
Console.WriteLine($"triple(7) = {triple(7)}");
```

**Expected output**

```text
compiled add(2, 3) = 5
triple(7) = 21
```

### Dynamic code generation

`DynamicMethod` emits CIL at run time and returns a delegate that calls it. The method is not part of any assembly, and the runtime discards it when no delegate refers to it. The example emits a method that multiplies its argument by 3. The `ILGenerator` class writes the instructions, and `OpCodes` supplies the opcode for each one.

```csharp
using System.Reflection.Emit;

DynamicMethod method = new("MultiplyByThree", typeof(int), new[] { typeof(int) });
ILGenerator il = method.GetILGenerator();
il.Emit(OpCodes.Ldarg_0);
il.Emit(OpCodes.Ldc_I4_3);
il.Emit(OpCodes.Mul);
il.Emit(OpCodes.Ret);

Func<int, int> multiply = (Func<int, int>)method.CreateDelegate(typeof(Func<int, int>));
Console.WriteLine($"MultiplyByThree(5) = {multiply(5)}");
```

**Expected output**

```text
MultiplyByThree(5) = 15
```

### `Reflection.Emit`

`AssemblyBuilder`, `ModuleBuilder`, and `TypeBuilder` define a new type at run time. `CreateType` completes the type, and the type can then be reflected and invoked like any other type. This example defines a `Greeter` class with a static `Hello` method that returns a string literal. The assembly uses `AssemblyBuilderAccess.Run`, so it lives only in memory and writes no file.

```csharp
using System.Reflection;
using System.Reflection.Emit;

AssemblyBuilder assembly = AssemblyBuilder.DefineDynamicAssembly(new AssemblyName("GeneratedAssembly"), AssemblyBuilderAccess.Run);
ModuleBuilder module = assembly.DefineDynamicModule("GeneratedAssembly");
TypeBuilder greeter = module.DefineType("Greeter", TypeAttributes.Public | TypeAttributes.Class);

MethodBuilder hello = greeter.DefineMethod("Hello", MethodAttributes.Public | MethodAttributes.Static, typeof(string), Type.EmptyTypes);
ILGenerator il = hello.GetILGenerator();
il.Emit(OpCodes.Ldstr, "generated hello");
il.Emit(OpCodes.Ret);

Type created = greeter.CreateType();
object? greeting = created.GetMethod("Hello")!.Invoke(null, null);
Console.WriteLine(greeting);
```

**Expected output**

```text
generated hello
```

### `dynamic` keyword

The `dynamic` type tells the compiler to skip static member checks for a variable. Each operation on a `dynamic` value binds at run time through the C# runtime binder. The keyword first shipped in C# 4 (.NET Framework 4.0). A member that does not exist throws `RuntimeBinderException` when the code runs.

```csharp
dynamic number = 5;
dynamic total = number + 10;
Console.WriteLine($"Total: {total}");
Console.WriteLine($"Runtime type: {((object)total).GetType().Name}");

dynamic text = "hello";
try
{
    Console.WriteLine(text.Missing);
}
catch (Microsoft.CSharp.RuntimeBinder.RuntimeBinderException ex)
{
    Console.WriteLine($"Caught: {ex.GetType().Name}");
}
```

**Expected output**

```text
Total: 15
Runtime type: Int32
Caught: RuntimeBinderException
```

### Dynamic Language Runtime

The Dynamic Language Runtime (DLR) is a library on top of the CLR. It provides dynamic dispatch for languages such as IronPython and for objects that define their own members at run time. `DynamicObject` is the base class for such objects. This example overrides `TryGetMember` so that reading any member returns a value built from the member name. `ExpandoObject` offers a ready-made version that stores members in a dictionary.

```csharp
using System.Dynamic;

dynamic config = new Settings();
Console.WriteLine(config.Timeout);
Console.WriteLine(config.Retries);

class Settings : DynamicObject
{
    public override bool TryGetMember(GetMemberBinder binder, out object? result)
    {
        result = $"value of {binder.Name}";
        return true;
    }
}
```

**Expected output**

```text
value of Timeout
value of Retries
```

### Runtime plugin systems

A plugin host finds the types that implement a contract, then creates them. The host does not reference the plugins at compile time. This example scans the running assembly for `IGreetingPlugin` implementations and creates each one. A production host loads plugin assemblies into an `AssemblyLoadContext`, as described in [CLR and Runtime Internals](11-clr-runtime-internals.md).

```csharp
using System.Reflection;

IEnumerable<IGreetingPlugin> plugins = Assembly.GetExecutingAssembly()
    .GetTypes()
    .Where(t => typeof(IGreetingPlugin).IsAssignableFrom(t) && t.IsClass && !t.IsAbstract)
    .OrderBy(t => t.Name)
    .Select(t => (IGreetingPlugin)Activator.CreateInstance(t)!);

foreach (IGreetingPlugin plugin in plugins)
{
    Console.WriteLine($"{plugin.Language}: {plugin.Greet("Ada")}");
}

interface IGreetingPlugin
{
    string Language { get; }

    string Greet(string name);
}

class EnglishGreeting : IGreetingPlugin
{
    public string Language => "English";

    public string Greet(string name) => $"Hello, {name}";
}

class FrenchGreeting : IGreetingPlugin
{
    public string Language => "French";

    public string Greet(string name) => $"Bonjour, {name}";
}
```

**Expected output**

```text
English: Hello, Ada
French: Bonjour, Ada
```

### Dependency injection through reflection

A dependency injection container reads the constructor parameters of a type with reflection, resolves each parameter type to an implementation, and calls the constructor. This example is a small container with one registration. It resolves `Greeter`, which needs an `IClock`, and the container supplies `FixedClock`. Production containers add lifetimes, scopes, and error reporting.

```csharp
using System.Reflection;

Dictionary<Type, Type> registrations = new()
{
    [typeof(IClock)] = typeof(FixedClock),
};

object Resolve(Type requested)
{
    Type implementation = registrations.TryGetValue(requested, out Type? mapped) ? mapped : requested;
    ConstructorInfo constructor = implementation.GetConstructors().Single();
    object[] arguments = constructor.GetParameters()
        .Select(p => Resolve(p.ParameterType))
        .ToArray();
    return constructor.Invoke(arguments)!;
}

Greeter greeter = (Greeter)Resolve(typeof(Greeter));
Console.WriteLine(greeter.Greet());

interface IClock
{
    string Now();
}

class FixedClock : IClock
{
    public string Now() => "12:00";
}

class Greeter
{
    private readonly IClock _clock;

    public Greeter(IClock clock)
    {
        _clock = clock;
    }

    public string Greet() => $"It is {_clock.Now()}";
}
```

**Expected output**

```text
It is 12:00
```

### Serialization metadata

`System.Text.Json` reads metadata from attributes such as `JsonPropertyName` to choose the JSON name of each property. By default, the serializer finds this metadata through reflection at run time. A `JsonSerializerContext` with `JsonSerializable` moves that work to compile time, which matters for trimming and Native AOT.

```csharp
using System.Text.Json;
using System.Text.Json.Serialization;

Person person = new() { FullName = "Ada", Age = 36 };
string json = JsonSerializer.Serialize(person);
Console.WriteLine(json);

class Person
{
    [JsonPropertyName("full_name")]
    public string FullName { get; set; } = "";

    public int Age { get; set; }
}
```

**Expected output**

```text
{"full_name":"Ada","Age":36}
```

### Trimming compatibility

The trimmer removes members that it cannot prove are used. Reflection that reads members by name can fail after trimming, because the trimmer does not see the name. The `DynamicallyAccessedMembers` attribute on a `Type` parameter tells the trimmer which members the method reads, so it keeps them. The trim analyzer then reports a warning for each call that passes a type without the required members.

Requires `<EnableTrimAnalyzer>true</EnableTrimAnalyzer>` in the project file.
```csharp
using System.Diagnostics.CodeAnalysis;
using System.Reflection;

ShowProperties(typeof(Person));

static void ShowProperties([DynamicallyAccessedMembers(DynamicallyAccessedMemberTypes.PublicProperties)] Type type)
{
    foreach (PropertyInfo property in type.GetProperties().OrderBy(p => p.Name))
    {
        Console.WriteLine(property.Name);
    }
}

class Person
{
    public string FullName { get; set; } = "";

    public int Age { get; set; }
}
```

**Expected output**

```text
Age
FullName
```

## Common pitfalls

- Calling `GetProperty`, `GetMethod`, or `GetField` with the wrong binding flags. A private member or a static member is missed, and the call returns `null`. Symptom: a `NullReferenceException` after the `!` operator. Fix: pass the flags that match the member, such as `BindingFlags.NonPublic | BindingFlags.Instance`, and check for `null` when the member may be absent.
- Invoking reflection in a hot loop. Each `Invoke` looks up argument types and boxes value types. Symptom: a loop that calls a method 10 million times runs many times slower than the direct call. Fix: cache the `MethodInfo`, or build a delegate once with `CreateDelegate` or an expression tree.
- Catching the wrong exception from `Invoke`. The method's exception is wrapped in `TargetInvocationException`. Symptom: a `catch` for the method's exception type never runs. Fix: catch `TargetInvocationException` and inspect `InnerException`.
- Compiling an expression tree inside a loop. `Compile` generates code each time it runs. Symptom: a loop slows down, and the process allocates heavily. Fix: compile once, store the delegate, and reuse it.
- Using `dynamic` where a static type fits. Member errors appear only when the code runs. Symptom: a `RuntimeBinderException` in production for a misspelled member. Fix: use the static type, and reserve `dynamic` for interop or late-bound data.
- Passing a type name to reflection that the trimmer removed. `Type.GetType` with a string finds nothing after trimming. Symptom: `null` returned in a publish build, but correct output under `dotnet run`. Fix: annotate the parameter with `DynamicallyAccessedMembers`, or use `typeof` so the trimmer sees the reference.
- Emitting CIL that leaves the wrong number of values on the stack. The runtime rejects the code when it runs. Symptom: an `InvalidProgramException` when the delegate or method is first called. Fix: count the stack effect of each instruction and end every path with `ret` that matches the return type.

## Mastery challenge

Create a plugin architecture that discovers and loads components dynamically.
