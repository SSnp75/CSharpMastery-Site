# C# Fundamentals

## Concept

C# is a statically typed language. The C# compiler reads source files and writes an assembly, a DLL or EXE file. The assembly does not contain machine code for the processor. It contains Common Intermediate Language (CIL) and metadata that describe each type and member. The compiler checks types before the program runs, so many mistakes stop the build instead of failing at run time.

The .NET SDK supplies the compiler, the base class library, project templates, and the `dotnet` command-line interface (CLI). A project targets a .NET version such as `net10.0`. The SDK does not run programs. The .NET runtime does. Its core is the Common Language Runtime (CLR), which loads the assembly, checks types while code runs, and manages memory through the garbage collector (GC).

When a method runs for the first time, the just-in-time (JIT) compiler translates that method's CIL into machine code for the current processor. Later calls reuse the machine code. The base class library provides types such as `List<T>` and `DateTime`. Namespaces group related types by name, and assemblies are the files the runtime loads.

## Syntax

```text
const <type> <constant-name> = <constant-expression>;
<type> <variable-name> = <expression>;
<return-type> <method-name>([ref | out | in] <type> <parameter-name> [= <default-value>])
```

Angle brackets mark parts you replace. Square brackets mark optional parts, and the vertical bar means choose one. A constant needs a value the compiler can compute, and later assignments to it fail to compile. A `ref` or `out` parameter cannot have a default value. Examples on this page use top-level statements, which need C# 9 (.NET 5) or later.

## Use cases

### C# architecture and ecosystem

C# is the language, and the .NET platform supplies the runtime and the libraries the language uses. The `object` type and `List<T>` come from the base class library, which is stored in assemblies that the runtime loads. This program prints the runtime major version and where two common types are defined.

```csharp
Console.WriteLine($"Runtime major version: {Environment.Version.Major}");
Console.WriteLine($"Assembly that defines object: {typeof(object).Assembly.GetName().Name}");
Console.WriteLine($"Namespace of List<int>: {typeof(List<int>).Namespace}");
```

**Expected output**

```text
Runtime major version: 10
Assembly that defines object: System.Private.CoreLib
Namespace of List<int>: System.Collections.Generic
```

### .NET SDK

The .NET SDK includes the compiler, the base class library, and project templates. This program prints the target framework that the SDK compiled it for and the major version of the runtime that runs it.

Requires .NET 10 SDK.

```csharp
Console.WriteLine($"Target framework: {AppContext.TargetFrameworkName}");
Console.WriteLine($"Runtime major version: {Environment.Version.Major}");
```

**Expected output**

```text
Target framework: .NETCoreApp,Version=v10.0
Runtime major version: 10
```

The `dotnet new console` command creates an SDK-style project file, and the SDK reads that file to build the program. The PowerShell commands below create a console project for .NET 10 and print its project file.

Requires .NET 10 SDK with the `dotnet` command on the PATH.

```powershell
dotnet new console --framework net10.0 --name SdkDemo --output SdkDemo
Get-Content SdkDemo/SdkDemo.csproj
```

**Expected output**

```text
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
  </PropertyGroup>
</Project>
```

### .NET runtime

The .NET runtime executes the compiled program. `RuntimeInformation.FrameworkDescription` names the runtime that is running the current process. This program checks that the name starts with `.NET` and prints the major version.

```csharp
using System.Runtime.InteropServices;

bool isDotNet = RuntimeInformation.FrameworkDescription.StartsWith(".NET", StringComparison.Ordinal);
Console.WriteLine($"Running on .NET: {isDotNet}");
Console.WriteLine($"Major version: {Environment.Version.Major}");
```

**Expected output**

```text
Running on .NET: True
Major version: 10
```

### .NET CLI

The `dotnet` CLI builds and runs projects from a terminal. This program prints the arguments it receives, so the output shows how command-line values reach a program. Run without arguments, it prints a count of zero.

Requires .NET 10 SDK.

```csharp
Console.WriteLine($"Argument count: {args.Length}");

for (int i = 0; i < args.Length; i++)
{
    Console.WriteLine($"args[{i}] = {args[i]}");
}
```

**Expected output**

```text
Argument count: 0
```

The `dotnet run` command passes any arguments after `--` to the program. For example, `dotnet run --project CliDemo -- alpha beta` prints two `args` lines. The PowerShell commands below create a console project and run it. The first command creates the project, and the second command builds it and runs it. The `dotnet run` command prints the program's output, and the earlier commands print status messages that are not shown here.

Requires .NET 10 SDK with the `dotnet` command on the PATH.

```powershell
dotnet new console --framework net10.0 --name CliDemo --output CliDemo
dotnet run --project CliDemo
```

**Expected output**

```text
Hello, World!
```

### Compilation process

The compiler writes the CIL for a project into an assembly file. This program reads the file path of its own assembly and checks that the file is a DLL. It also checks that the assembly is not dynamic, which means it was loaded from disk and not generated in memory.

```csharp
string assemblyPath = typeof(Program).Assembly.Location;
Console.WriteLine($"Assembly file extension: {Path.GetExtension(assemblyPath)}");
Console.WriteLine($"Assembly is dynamic: {typeof(Program).Assembly.IsDynamic}");
```

**Expected output**

```text
Assembly file extension: .dll
Assembly is dynamic: False
```

### Common Intermediate Language (CIL)

A method body in an assembly is stored as CIL bytes until the JIT compiler translates it. Reflection gives access to those bytes through `MethodBody.GetILAsByteArray`. This program reads the CIL of the `Add` method, confirms it is not empty, and then calls the method.

```csharp
using System.Reflection;

MethodInfo add = typeof(MathOps).GetMethod(nameof(MathOps.Add))!;
byte[] cil = add.GetMethodBody()!.GetILAsByteArray()!;
Console.WriteLine($"Method body has CIL: {cil.Length > 0}");
Console.WriteLine($"Add(2, 3) returns {add.Invoke(null, new object[] { 2, 3 })}");

public static class MathOps
{
    public static int Add(int a, int b) => a + b;
}
```

**Expected output**

```text
Method body has CIL: True
Add(2, 3) returns 5
```

### Common Language Runtime (CLR)

The CLR enforces type safety while the program runs. A cast from `object` to `string` compiles, because the compiler cannot know the runtime type. The CLR checks the cast when it runs and throws `InvalidCastException` when the object is an `int`.

```csharp
object value = 42;
Console.WriteLine($"Runtime type: {value.GetType().FullName}");

try
{
    string text = (string)value;
    Console.WriteLine(text);
}
catch (InvalidCastException ex)
{
    Console.WriteLine($"Caught {ex.GetType().Name}");
}
```

**Expected output**

```text
Runtime type: System.Int32
Caught InvalidCastException
```

### just-in-time (JIT) compilation

The JIT compiler turns CIL into machine code. `RuntimeFeature.IsDynamicCodeSupported` reports whether the runtime can compile code at run time. The JIT runtime returns `True`, and a Native AOT program returns `False`.

```csharp
using System.Runtime.CompilerServices;

Console.WriteLine($"Dynamic code supported: {RuntimeFeature.IsDynamicCodeSupported}");
Console.WriteLine($"Dynamic code compiled: {RuntimeFeature.IsDynamicCodeCompiled}");
```

**Expected output**

```text
Dynamic code supported: True
Dynamic code compiled: True
```

### Variables and constants

A variable holds a value that can change. A `const` field holds a value fixed at compile time, and the compiler writes that value into each place the constant is used. This program assigns a new value to a variable and prints two constants.

```csharp
using System.Globalization;

int count = 3;
count = 4;

const string Title = "Ledger";
const double TaxRate = 0.2;

Console.WriteLine($"count = {count}");
Console.WriteLine($"Title = {Title}");
Console.WriteLine($"TaxRate = {TaxRate.ToString(CultureInfo.InvariantCulture)}");
```

**Expected output**

```text
count = 4
Title = Ledger
TaxRate = 0.2
```

### Built-in data types

Built-in data types are keywords such as `int`, `long`, `double`, `bool`, `char`, `string`, and `decimal`. Each keyword is an alias for a type in the `System` namespace. The `sizeof` operator reports the storage size of the numeric, `bool`, and `char` types, which are value types.

```csharp
using System.Globalization;

int count = 42;
long population = 9_000_000_000L;
double ratio = 0.75;
bool ready = true;
char grade = 'A';
string name = "Ada";
decimal price = 19.99m;

Console.WriteLine($"int: {count}, size {sizeof(int)} bytes");
Console.WriteLine($"long: {population}, size {sizeof(long)} bytes");
Console.WriteLine($"double: {ratio.ToString(CultureInfo.InvariantCulture)}, size {sizeof(double)} bytes");
Console.WriteLine($"bool: {ready}, size {sizeof(bool)} byte");
Console.WriteLine($"char: {grade}, size {sizeof(char)} bytes");
Console.WriteLine($"string: {name}, length {name.Length}");
Console.WriteLine($"decimal: {price.ToString(CultureInfo.InvariantCulture)}");
```

**Expected output**

```text
int: 42, size 4 bytes
long: 9000000000, size 8 bytes
double: 0.75, size 8 bytes
bool: True, size 1 byte
char: A, size 2 bytes
string: Ada, length 3
decimal: 19.99
```

### Value types vs. reference types

A value type, such as a struct, stores its data directly in the variable, so assigning it copies the whole value. A reference type, such as a class, stores a reference to an object, so two variables can refer to the same object. This program shows both behaviors with a `Point` struct and a `Settings` class.

```csharp
Point firstPoint = new Point { X = 1, Y = 2 };
Point copyOfPoint = firstPoint;
copyOfPoint.X = 10;
Console.WriteLine($"firstPoint.X = {firstPoint.X}, copyOfPoint.X = {copyOfPoint.X}");

Settings firstSettings = new Settings { Level = 1 };
Settings sharedSettings = firstSettings;
sharedSettings.Level = 10;
Console.WriteLine($"firstSettings.Level = {firstSettings.Level}, sharedSettings.Level = {sharedSettings.Level}");
Console.WriteLine($"Same object: {ReferenceEquals(firstSettings, sharedSettings)}");

public struct Point
{
    public int X { get; set; }
    public int Y { get; set; }
}

public class Settings
{
    public int Level { get; set; }
}
```

**Expected output**

```text
firstPoint.X = 1, copyOfPoint.X = 10
firstSettings.Level = 10, sharedSettings.Level = 10
Same object: True
```

### Operators and expressions

Operators combine operands into expressions. Integer division drops the fractional part, so `17 / 5` produces `3`. The `%` operator returns the remainder, and the `is` pattern operator tests a value against a pattern. This program prints each result.

```csharp
using System.Globalization;

int a = 17;
int b = 5;

Console.WriteLine($"a + b = {a + b}");
Console.WriteLine($"a / b = {a / b}");
Console.WriteLine($"a % b = {a % b}");
Console.WriteLine($"(double)a / b = {((double)a / b).ToString(CultureInfo.InvariantCulture)}");
Console.WriteLine($"a << 2 = {a << 2}");
Console.WriteLine($"a > b && b > 0 = {a > b && b > 0}");
Console.WriteLine($"a is between 10 and 20 = {a is > 10 and < 20}");
```

**Expected output**

```text
a + b = 22
a / b = 3
a % b = 2
(double)a / b = 3.4
a << 2 = 68
a > b && b > 0 = True
a is between 10 and 20 = True
```

### Type conversion and casting

An implicit conversion happens when the value always fits, such as `int` to `long`. An explicit cast, written as `(type)value`, is needed when data can be lost or the type is only known at run time. Parsing converts text to a number. The `as` operator returns `null` instead of throwing when a reference conversion fails.

```csharp
using System.Globalization;

int small = 42;
long widened = small;
int narrowed = (int)widened;

double measured = 9.75;
int truncated = (int)measured;

int parsed = int.Parse("123", CultureInfo.InvariantCulture);
bool couldParse = int.TryParse("12a", out int fromText);

object boxedText = "hello";
string? text = boxedText as string;

Console.WriteLine($"widened: {widened}");
Console.WriteLine($"narrowed: {narrowed}");
Console.WriteLine($"truncated: {truncated}");
Console.WriteLine($"parsed: {parsed}");
Console.WriteLine($"TryParse succeeded: {couldParse}, fromText: {fromText}");
Console.WriteLine($"as string: {text}");

try
{
    int invalid = (int)boxedText;
    Console.WriteLine(invalid);
}
catch (InvalidCastException ex)
{
    Console.WriteLine($"Caught {ex.GetType().Name}");
}
```

**Expected output**

```text
widened: 42
narrowed: 42
truncated: 9
parsed: 123
TryParse succeeded: False, fromText: 0
as string: hello
Caught InvalidCastException
```

### Boxing and unboxing

Boxing copies a value type into a new object on the managed heap. Unboxing copies the value back out with a cast to the exact value type. Changing the original `int` after boxing does not change the boxed copy. Unboxing to a different value type, such as `long`, throws `InvalidCastException`.

```csharp
int number = 123;
object boxed = number;
number = 456;

Console.WriteLine($"boxed: {boxed}, number: {number}");

int unboxed = (int)boxed;
Console.WriteLine($"unboxed: {unboxed}");

try
{
    _ = (long)boxed;
}
catch (InvalidCastException ex)
{
    Console.WriteLine($"Caught {ex.GetType().Name}");
}
```

**Expected output**

```text
boxed: 123, number: 456
unboxed: 123
Caught InvalidCastException
```

### Conditional statements

An `if` statement runs a block when its condition is `true`, and `else if` tests another condition when the first one is `false`. A switch expression picks one value from a list of patterns. Relational patterns such as `>= 90` need C# 9 (.NET 5). This program uses both forms on the same score.

```csharp
int score = 85;

if (score >= 90)
{
    Console.WriteLine("if branch: A");
}
else if (score >= 80)
{
    Console.WriteLine("if branch: B");
}
else
{
    Console.WriteLine("if branch: C");
}

string letter = score switch
{
    >= 90 => "A",
    >= 80 => "B",
    _ => "C",
};
Console.WriteLine($"switch expression: {letter}");
```

**Expected output**

```text
if branch: B
switch expression: B
```

### Loops and iteration

A `for` loop runs a counted body, a `while` loop checks its condition before each pass, and a `do` loop checks after each pass. A `foreach` loop visits each element of a collection. The `continue` statement skips to the next element, and the `break` statement ends the loop. The array below uses a collection expression, which needs C# 12 (.NET 8).

```csharp
int total = 0;
for (int i = 1; i <= 5; i++)
{
    total += i;
}
Console.WriteLine($"for total: {total}");

int countdown = 3;
while (countdown > 0)
{
    Console.WriteLine($"while: {countdown}");
    countdown--;
}

int attempts = 0;
do
{
    attempts++;
} while (attempts < 2);
Console.WriteLine($"do-while attempts: {attempts}");

string[] fruits = ["apple", "banana", "cherry", "date"];
foreach (string fruit in fruits)
{
    if (fruit == "banana")
    {
        continue;
    }

    if (fruit == "date")
    {
        break;
    }

    Console.WriteLine($"foreach: {fruit}");
}
```

**Expected output**

```text
for total: 15
while: 3
while: 2
while: 1
do-while attempts: 2
foreach: apple
foreach: cherry
```

### Methods and parameters

A method receives copies of its value parameters, so changes to a parameter inside the method do not reach the caller. A `params` parameter accepts any number of arguments, and it is an array inside the method. This program shows both behaviors.

```csharp
static int Square(int value)
{
    value = value * value;
    return value;
}

static int Sum(params int[] numbers)
{
    int total = 0;
    foreach (int number in numbers)
    {
        total += number;
    }

    return total;
}

int x = 4;
int result = Square(x);
Console.WriteLine($"x = {x}, result = {result}");
Console.WriteLine($"Sum = {Sum(1, 2, 3)}");
Console.WriteLine($"Sum of none = {Sum()}");
```

**Expected output**

```text
x = 4, result = 16
Sum = 6
Sum of none = 0
```

### Named and optional arguments

An optional parameter has a default value, so a caller can omit it. A named argument, written as `name: value`, binds a value to a parameter by its name, so the caller can pass arguments in any order. Named arguments make calls readable when a method has several optional parameters.

```csharp
static string Greet(string name, string greeting = "Hello", int times = 1)
{
    string line = $"{greeting}, {name}!";
    return string.Join(" ", Enumerable.Repeat(line, times));
}

Console.WriteLine(Greet("Ada"));
Console.WriteLine(Greet("Ada", times: 2));
Console.WriteLine(Greet(greeting: "Hi", name: "Lin"));
```

**Expected output**

```text
Hello, Ada!
Hello, Ada! Hello, Ada!
Hi, Lin!
```

### `ref`

A `ref` parameter receives a reference to the caller's variable, so the method can change that variable. The caller must write `ref` at the call site, and the variable must have a value before the call. This method increments the caller's `count`.

```csharp
static void Increment(ref int value)
{
    value++;
}

int count = 10;
Increment(ref count);
Console.WriteLine($"count after Increment: {count}");
```

**Expected output**

```text
count after Increment: 11
```

### `out`

An `out` parameter returns a value through the parameter list. The method must assign every `out` parameter before it returns, and the caller can declare the variable inline with `out int name`. The `TryDivide` method returns `false` when the divisor is zero, and it still assigns the `quotient` parameter.

```csharp
static bool TryDivide(int dividend, int divisor, out int quotient)
{
    if (divisor == 0)
    {
        quotient = 0;
        return false;
    }

    quotient = dividend / divisor;
    return true;
}

if (TryDivide(10, 2, out int first))
{
    Console.WriteLine($"10 / 2 = {first}");
}

bool second = TryDivide(1, 0, out int fallback);
Console.WriteLine($"1 / 0 succeeded: {second}, value: {fallback}");
```

**Expected output**

```text
10 / 2 = 5
1 / 0 succeeded: False, value: 0
```

### `in`

An `in` parameter passes a value by read-only reference. The method reads the caller's value without copying it, and the compiler rejects any assignment to the parameter. Passing a read-only reference matters most for large structs. The `in` modifier needs C# 7.2 or later.

```csharp
static int ManhattanLength(in Point3D point)
{
    return Math.Abs(point.X) + Math.Abs(point.Y) + Math.Abs(point.Z);
}

Point3D origin = new Point3D { X = 1, Y = -2, Z = 3 };
Console.WriteLine($"Length: {ManhattanLength(in origin)}");
Console.WriteLine($"Length of literal: {ManhattanLength(new Point3D { X = 0, Y = 0, Z = -4 })}");

public struct Point3D
{
    public int X { get; init; }
    public int Y { get; init; }
    public int Z { get; init; }
}
```

**Expected output**

```text
Length: 6
Length of literal: 4
```

### Exception handling

A `try` block runs code that might throw an exception. A `catch` block handles a matching exception type, and a `finally` block runs whether or not an exception occurred. The `Divide` method throws `DivideByZeroException` with a message, and the `catch` block prints the type name and the message.

```csharp
static int Divide(int dividend, int divisor)
{
    if (divisor == 0)
    {
        throw new DivideByZeroException("divisor must not be zero");
    }

    return dividend / divisor;
}

try
{
    Console.WriteLine($"10 / 2 = {Divide(10, 2)}");
    Console.WriteLine($"1 / 0 = {Divide(1, 0)}");
}
catch (DivideByZeroException ex)
{
    Console.WriteLine($"Caught {ex.GetType().Name}: {ex.Message}");
}
finally
{
    Console.WriteLine("Finally block ran.");
}
```

**Expected output**

```text
10 / 2 = 5
Caught DivideByZeroException: divisor must not be zero
Finally block ran.
```

### Namespaces and assemblies

A namespace groups types under a dotted name, and a `using` directive lets the code refer to those types by their short names. An assembly is the compiled unit that holds the types. This program declares a `Product` class in the `Shop.Models` namespace and prints its full name.

```csharp
using Shop.Models;

Product item = new Product { Name = "Keyboard", Price = 49 };
Console.WriteLine($"{item.Name} costs {item.Price}");
Console.WriteLine($"Full type name: {typeof(Product).FullName}");

namespace Shop.Models
{
    public class Product
    {
        public string Name { get; set; } = "";
        public int Price { get; set; }
    }
}
```

**Expected output**

```text
Keyboard costs 49
Full type name: Shop.Models.Product
```

### Nullable value and reference types

A nullable value type, written `int?`, is an instance of `Nullable<T>` that can hold no value. A nullable reference type, written `string?`, tells the compiler that `null` is allowed. The null-conditional operator `?.` and the null-coalescing operator `??` handle a missing value without an exception.

```csharp
int? maybeNumber = null;
string? maybeName = null;

Console.WriteLine($"maybeNumber has value: {maybeNumber.HasValue}");
Console.WriteLine($"maybeName length: {maybeName?.Length ?? 0}");
Console.WriteLine($"maybeName or default: {maybeName ?? "unknown"}");

maybeNumber = 7;
if (maybeNumber is int number)
{
    Console.WriteLine($"number: {number}");
}
```

**Expected output**

```text
maybeNumber has value: False
maybeName length: 0
maybeName or default: unknown
number: 7
```

## Common pitfalls

- Dividing two `int` values and expecting a fraction. The result is truncated, so `17 / 5` prints `3`. Convert one operand to `double` before dividing.
- Assuming a copy of a struct shares changes with the original. Assigning a struct copies it, so the change to the copy does not reach the original. Use a class when several variables must share one object.
- Casting an `object` to a value type that does not match the boxed type. The program throws `InvalidCastException` at the cast. Test the type first with `is`, or use the exact boxed type.
- Calling `.Value` on a `null` nullable value type. The program throws `InvalidOperationException`. Check `HasValue` first, or use `??` to supply a default.
- Assigning a nullable value to a non-nullable variable, as in `int y = maybeNumber;`. The compiler reports error CS0266. Use `maybeNumber ?? 0` or `GetValueOrDefault()` instead.
- Using a `ref` argument before the variable has a value. The compiler reports error CS0165. Assign the variable before the call.
- Returning from a method without assigning an `out` parameter. The compiler reports error CS0177. Assign every `out` parameter on every return path.
- Letting a `switch` section fall through to the next case. The compiler reports error CS0163. End each section with `break`, `return`, or `throw`.
- Storing money in a `double`. Binary floating-point values cannot represent most decimal fractions exactly, so totals drift. Use `decimal` for currency.
- Catching `Exception` and doing nothing. Failures disappear, and the program continues in a bad state. Catch the specific exception type, log the error, and rethrow with `throw;`, which keeps the original stack trace.
- Changing a default value in a library and expecting old callers to pick it up. Callers compiled against the old assembly keep the old default until they are rebuilt. Add a new overload when the default must change for existing callers.
- Reading a member of a nullable reference type without checking it, as in `string? name = null; int length = name.Length;`. The compiler reports warning CS8602, and the program throws `NullReferenceException` at run time. Check for `null` first, or use `?.` to read the member.

## Mastery challenge

Explain exactly what happens from writing C# source code to executing the compiled program.
