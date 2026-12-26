# CLR and Runtime Internals

## Concept

The C# compiler does not produce machine code. It produces Common Intermediate Language (CIL) and stores that CIL in an assembly, along with metadata that describes every type and member. At run time, the Common Language Runtime (CLR) loads the assembly, checks types, and executes the CIL. The CLR also manages memory, exceptions, and threads for managed code.

The CLR turns CIL into machine code with just-in-time (JIT) compilation. A method is compiled the first time it runs. Tiered compilation first produces fast, lightly optimized code, then recompiles frequently called methods with full optimization. ReadyToRun (R2R) moves part of this work to publish time by storing precompiled native code beside the CIL. Native AOT moves all of it to publish time and produces a native executable that contains no JIT compiler.

The CLR keeps a method table for each type. The method table links to the base type and holds a virtual method table, which is a list of slots that point to the implementation of each virtual method. A virtual call reads the slot for the object's runtime type, so the most derived override runs. A non-virtual call is bound to a method when the compiler builds the code. For generic types, the JIT generates separate native code for each value type argument, while all reference type arguments share one copy of the code.

These details explain slow startup, high memory use, and surprising dispatch results. Measure the behavior with runtime diagnostics and disassembly before you change code.

## Syntax

```text
<access-modifier> virtual <return-type> <method-name>(<parameter-list>)
<access-modifier> override <return-type> <method-name>(<parameter-list>)
<access-modifier> abstract <return-type> <method-name>(<parameter-list>);
<access-modifier> sealed override <return-type> <method-name>(<parameter-list>)
```

A `virtual` method gets a slot in the virtual method table of the type that declares it. An `override` method reuses the slot of the method it overrides, so calls through the base type reach the new implementation. An `abstract` method has no body, and each non-abstract derived type must override it. A `sealed override` ends the chain, so no derived class can override that method again.

## Use cases

### Common Language Runtime

The CLR loads and runs every managed assembly. This example reads the runtime major version, the assembly that holds `object`, and whether the process uses server garbage collection. Print only the major version, because the full version string changes with each patch release.

```csharp
Console.WriteLine($"Runtime major version: {Environment.Version.Major}");
Console.WriteLine($"Core library: {typeof(object).Assembly.GetName().Name}");
Console.WriteLine($"Server GC enabled: {System.Runtime.GCSettings.IsServerGC}");
```

**Expected output**

```text
Runtime major version: 10
Core library: System.Private.CoreLib
Server GC enabled: False
```

### Common Intermediate Language

The compiler stores the CIL for each method in its method body. `MethodBody.GetILAsByteArray` returns those bytes. Each byte is an opcode or an operand. In this example, `0x02` is `ldarg.0`, `0x03` is `ldarg.1`, `0x58` is `add`, and `0x2A` is `ret`.

```csharp
using System.Reflection;

MethodInfo add = typeof(Calc).GetMethod("Add")!;
byte[] il = add.GetMethodBody()!.GetILAsByteArray()!;
Console.WriteLine($"CIL bytes: {Convert.ToHexString(il)}");

static class Calc
{
    public static int Add(int a, int b) => a + b;
}
```

**Expected output**

```text
CIL bytes: 0203582A
```

### Metadata

Metadata records the types, members, parameters, and attributes in an assembly. Reflection reads this metadata without running the method. This example reads the parameter names and types of `Calc.Add`, and the message of the `Obsolete` attribute on `Calc.Old`.

```csharp
using System.Reflection;

MethodInfo add = typeof(Calc).GetMethod("Add")!;
foreach (ParameterInfo parameter in add.GetParameters())
{
    Console.WriteLine($"{parameter.Name}: {parameter.ParameterType.Name}");
}

ObsoleteAttribute? note = typeof(Calc).GetMethod("Old")!.GetCustomAttribute<ObsoleteAttribute>();
Console.WriteLine($"Obsolete message: {note?.Message}");

static class Calc
{
    public static int Add(int a, int b) => a + b;

    [Obsolete("Use Add instead.")]
    public static int Old() => 0;
}
```

**Expected output**

```text
a: Int32
b: Int32
Obsolete message: Use Add instead.
```

### Assemblies

An assembly is the unit that the CLR loads. It holds CIL, metadata, and resources, and it has a name and version. Each library type belongs to one assembly. This example shows the assembly that holds `List<T>` and `Console`.

```csharp
Console.WriteLine($"List<int> is in: {typeof(List<int>).Assembly.GetName().Name}");
Console.WriteLine($"Console is in: {typeof(Console).Assembly.GetName().Name}");
Console.WriteLine($"string and object share an assembly: {typeof(string).Assembly == typeof(object).Assembly}");
```

**Expected output**

```text
List<int> is in: System.Private.CoreLib
Console is in: System.Console
string and object share an assembly: True
```

### Assembly loading

The runtime loads an assembly the first time code needs one of its types. Code can also load an assembly by name with `Assembly.Load`. A name that the runtime cannot find throws `FileNotFoundException`.

```csharp
using System.Reflection;

Assembly collections = Assembly.Load(new AssemblyName("System.Collections"));
Console.WriteLine($"Loaded: {collections.GetName().Name}");

try
{
    Assembly.Load(new AssemblyName("No.Such.Assembly"));
}
catch (FileNotFoundException ex)
{
    Console.WriteLine($"Caught: {ex.GetType().Name}");
}
```

**Expected output**

```text
Loaded: System.Collections
Caught: FileNotFoundException
```

### `AssemblyLoadContext`

An `AssemblyLoadContext` is a boundary that isolates a set of loaded assemblies. The default context holds the shared framework. A collectible context can release its assemblies after `Unload` and a garbage collection, which is how plugin hosts reload code. This example creates a collectible context and checks the default context for `List<int>`. The type first shipped in .NET Core 3.0.

```csharp
using System.Runtime.Loader;

AssemblyLoadContext isolated = new("plugins", isCollectible: true);
Console.WriteLine($"Name: {isolated.Name}, collectible: {isolated.IsCollectible}");
Console.WriteLine($"Assemblies loaded: {isolated.Assemblies.Count()}");

AssemblyLoadContext? owner = AssemblyLoadContext.GetLoadContext(typeof(List<int>).Assembly);
Console.WriteLine($"List<int> context is default: {owner == AssemblyLoadContext.Default}");

isolated.Unload();
Console.WriteLine("Unload requested.");
```

**Expected output**

```text
Name: plugins, collectible: True
Assemblies loaded: 0
List<int> context is default: True
Unload requested.
```

### JIT compilation

The JIT compiler translates a method's CIL into machine code the first time that method runs. `JitInfo.GetCompiledMethodCount` (.NET 6 or later) returns the number of methods compiled so far. Passing `currentThread: true` counts only the calling thread, which keeps the result stable. This example checks that the first call to a new method triggers compilation.

```csharp
using System.Runtime;

static int Square(int x) => x * x;

long before = JitInfo.GetCompiledMethodCount(currentThread: true);
int result = Square(7);
long after = JitInfo.GetCompiledMethodCount(currentThread: true);

Console.WriteLine($"Square(7) = {result}");
Console.WriteLine($"JIT compiled code during the call: {after > before}");
```

**Expected output**

```text
Square(7) = 49
JIT compiled code during the call: True
```

### Tiered compilation

Tiered compilation is on by default in .NET Core 3.0 and later. The runtime first compiles each method quickly, then recompiles hot methods with full optimization. `MethodImplOptions.AggressiveOptimization` skips the quick tier for one method, so that method is optimized on its first compilation. The flag is visible through `GetMethodImplementationFlags`. Tiered compilation as a whole is set in the runtime configuration file, not in C# code.

```csharp
using System.Reflection;
using System.Runtime.CompilerServices;

MethodInfo run = typeof(Worker).GetMethod("Run")!;
MethodImplAttributes flags = run.GetMethodImplementationFlags();
Console.WriteLine($"AggressiveOptimization: {flags.HasFlag(MethodImplAttributes.AggressiveOptimization)}");
Console.WriteLine($"Result: {Worker.Run(4)}");

static class Worker
{
    [MethodImpl(MethodImplOptions.AggressiveOptimization)]
    public static int Run(int n)
    {
        int sum = 0;
        for (int i = 1; i <= n; i++)
        {
            sum += i;
        }

        return sum;
    }
}
```

**Expected output**

```text
AggressiveOptimization: True
Result: 10
```

### ReadyToRun

ReadyToRun compiles CIL to native code at publish time and stores the native code in the assembly. The runtime uses that native code, so the method is not JIT compiled when it first runs. This program is the same JIT check as the previous use case with a different method. Run the published executable to get the output below. Under `dotnet run`, the same program prints `True`.

Requires `<PublishReadyToRun>true</PublishReadyToRun>` in the project file and a publish with a runtime identifier (`dotnet publish -c Release -r win-x64`).
```csharp
using System.Runtime;

static int Cube(int x) => x * x * x;

long before = JitInfo.GetCompiledMethodCount(currentThread: true);
int result = Cube(3);
long after = JitInfo.GetCompiledMethodCount(currentThread: true);

Console.WriteLine($"Cube(3) = {result}");
Console.WriteLine($"JIT compiled code during the call: {after > before}");
```

**Expected output**

```text
Cube(3) = 27
JIT compiled code during the call: False
```

### Native AOT

Native AOT compiles the whole program to a native executable before run time. The published program contains no JIT compiler, so it cannot generate code at run time. `RuntimeFeature.IsDynamicCodeSupported` reports whether the process can generate code. The output below is for the published executable. Under `dotnet run`, the same program prints `True`.

Requires `<PublishAot>true</PublishAot>` in the project file and a publish with a runtime identifier (`dotnet publish -c Release -r win-x64`).
```csharp
using System.Runtime.CompilerServices;

Console.WriteLine($"Dynamic code supported: {RuntimeFeature.IsDynamicCodeSupported}");
```

**Expected output**

```text
Dynamic code supported: False
```

### Runtime type system

The runtime records each type's base type, whether it is a value type, and whether it is a generic type definition. The `Type` object exposes these facts. `int` derives from `System.ValueType`, and `List<int>` derives from `object`.

```csharp
Console.WriteLine($"int base: {typeof(int).BaseType!.FullName}");
Console.WriteLine($"List<int> base: {typeof(List<int>).BaseType!.FullName}");
Console.WriteLine($"int is value type: {typeof(int).IsValueType}");
Console.WriteLine($"List<> is generic definition: {typeof(List<>).IsGenericTypeDefinition}");
```

**Expected output**

```text
int base: System.ValueType
List<int> base: System.Object
int is value type: True
List<> is generic definition: True
```

### Method dispatch

A virtual call runs the override for the object's runtime type. A non-virtual method binds to the method of the variable's static type. A method hidden with `new` also binds to the static type, so the base class method runs when the variable has the base type. This example calls the same object through two variable types.

```csharp
Animal pet = new Dog();
Console.WriteLine(pet.Speak());
Console.WriteLine(pet.Describe());

Dog dog = new Dog();
Console.WriteLine(dog.Describe());

class Animal
{
    public virtual string Speak() => "...";

    public string Describe() => "Animal";
}

class Dog : Animal
{
    public override string Speak() => "Woof";

    public new string Describe() => "Dog";
}
```

**Expected output**

```text
Woof
Animal
Dog
```

### Virtual method tables

Each virtual method has a slot in the virtual method table. An override reuses the slot of the method it overrides. `GetBaseDefinition` returns the method that first declared the slot, so comparing it with the declaring type shows where the implementation came from.

```csharp
using System.Reflection;

MethodInfo speakOnDog = typeof(Dog).GetMethod("Speak")!;
Console.WriteLine($"Declared on: {speakOnDog.DeclaringType!.Name}");
Console.WriteLine($"Slot base: {speakOnDog.GetBaseDefinition().DeclaringType!.Name}");
Console.WriteLine($"Is virtual: {speakOnDog.IsVirtual}");

class Animal
{
    public virtual string Speak() => "...";
}

class Dog : Animal
{
    public override string Speak() => "Woof";
}
```

**Expected output**

```text
Declared on: Dog
Slot base: Animal
Is virtual: True
```

### Generic type specialization

The JIT generates separate native code for each closed generic type over a value type, such as `Counter<int>`. Reference type arguments share one native code body, so `Counter<string>` and `Counter<object>` use the same code. Each closed generic type still has its own static fields. This example shows that the static field of each closed type counts separately.

```csharp
Counter<int>.Count++;
Counter<int>.Count++;
Counter<string>.Count++;

Console.WriteLine($"Counter<int>.Count = {Counter<int>.Count}");
Console.WriteLine($"Counter<string>.Count = {Counter<string>.Count}");
Console.WriteLine($"Counter<object>.Count = {Counter<object>.Count}");

class Counter<T>
{
    public static int Count;
}
```

**Expected output**

```text
Counter<int>.Count = 2
Counter<string>.Count = 1
Counter<object>.Count = 0
```

### Exception handling internals

The runtime handles an exception in two passes. The first pass searches for a matching `catch` and runs its exception filter (`when`). The second pass unwinds the stack, runs each `finally` block, and then runs the selected `catch` block. A filter therefore runs before an inner `finally` block.

```csharp
try
{
    try
    {
        throw new InvalidOperationException("boom");
    }
    finally
    {
        Console.WriteLine("inner finally");
    }
}
catch (InvalidOperationException ex) when (ShouldHandle(ex.Message))
{
    Console.WriteLine("catch block");
}

static bool ShouldHandle(string message)
{
    Console.WriteLine($"filter: {message}");
    return true;
}
```

**Expected output**

```text
filter: boom
inner finally
catch block
```

### Garbage collector internals

The garbage collector (GC) places a new object in generation 0. An object that survives a collection moves to the next generation. `GC.GetGeneration` reports the generation of an object, and `GC.Collect` with a generation number forces a collection of that generation and younger ones. Forced collections are useful for diagnostics. They are rarely useful in production code.

```csharp
object survivor = new object();
Console.WriteLine($"Generation after allocation: {GC.GetGeneration(survivor)}");

GC.Collect(0);
Console.WriteLine($"Generation after gen 0 collection: {GC.GetGeneration(survivor)}");

GC.Collect(1);
Console.WriteLine($"Generation after gen 1 collection: {GC.GetGeneration(survivor)}");

GC.KeepAlive(survivor);
```

**Expected output**

```text
Generation after allocation: 0
Generation after gen 0 collection: 1
Generation after gen 1 collection: 2
```

### Runtime diagnostics

The runtime publishes diagnostic events through `EventSource`. An `EventListener` subscribes to the `Microsoft-Windows-DotNETRuntime` source and receives garbage collection events when the keyword `0x1` is enabled. Tools such as `dotnet-counters` and `dotnet-trace` read the same events. Runtime events arrive on a background thread, so this example waits for the first event before it prints.

```csharp
using System.Diagnostics.Tracing;

using GcListener listener = new();
GC.Collect();

for (int i = 0; i < 500 && Volatile.Read(ref listener.GcStarts) == 0; i++)
{
    Thread.Sleep(10);
}

Console.WriteLine($"GC start event observed: {listener.GcStarts > 0}");

sealed class GcListener : EventListener
{
    public int GcStarts;

    protected override void OnEventSourceCreated(EventSource source)
    {
        if (source.Name == "Microsoft-Windows-DotNETRuntime")
        {
            EnableEvents(source, EventLevel.Informational, (EventKeywords)0x1);
        }
    }

    protected override void OnEventWritten(EventWrittenEventArgs eventData)
    {
        if (eventData.EventName != null && eventData.EventName.StartsWith("GCStart", StringComparison.Ordinal))
        {
            Interlocked.Increment(ref GcStarts);
        }
    }
}
```

**Expected output**

```text
GC start event observed: True
```

### CIL inspection

CIL inspection decodes the bytes of a method body into opcode names. The `System.Reflection.Emit.OpCodes` class has one static field for each opcode, and each field holds an `OpCode` with a name and a byte value. This example builds a lookup from byte value to name, then decodes the body of `Calc.Add`.

```csharp
using System.Reflection;
using System.Reflection.Emit;

byte[] il = typeof(Calc).GetMethod("Add")!.GetMethodBody()!.GetILAsByteArray()!;

Dictionary<byte, string> names = new();
foreach (FieldInfo field in typeof(OpCodes).GetFields(BindingFlags.Public | BindingFlags.Static))
{
    OpCode opCode = (OpCode)field.GetValue(null)!;
    if (opCode.Size == 1)
    {
        names[(byte)opCode.Value] = opCode.Name!;
    }
}

Console.WriteLine(string.Join(" ", il.Select(b => names[b])));

static class Calc
{
    public static int Add(int a, int b) => a + b;
}
```

**Expected output**

```text
ldarg.0 ldarg.1 add ret
```

### Disassembly

Disassembly shows the machine code that the JIT produced for a method. The .NET runtime prints a JIT disassembly listing when the `DOTNET_JitDisasm` environment variable names a method. This program calls `Calc.Add`, which is marked `NoInlining` so the JIT compiles it as a separate method. Set `$env:DOTNET_JitDisasm = "Calc:Add"` and then run `dotnet run -c Release` in the same PowerShell session. The first line of the listing is `; Assembly listing for method Calc:Add(int,int):int (Tier0)`, where `Tier0` names the JIT tier. The machine code after the header depends on the CPU architecture, so compare it on the same machine only.

```csharp
using System.Runtime.CompilerServices;

Console.WriteLine(Calc.Add(2, 3));

static class Calc
{
    [MethodImpl(MethodImplOptions.NoInlining)]
    public static int Add(int a, int b) => a + b;
}
```

**Expected output**

```text
5
```

## Common pitfalls

- Measuring the first call as the typical cost. The first call includes JIT compilation, so it is slower than later calls. Symptom: a single timed call looks expensive. Fix: warm up the method with a few calls, or measure with BenchmarkDotNet in a Release build.
- Hiding a base method with `new` when you meant to override it. Symptom: calls through the base type run the base method. Fix: mark the base method `virtual` and use `override` in the derived class.
- Calling `GC.Collect` in normal request or game loops. Symptom: periodic pauses with little memory gained. Fix: remove the forced collections, and use them only in diagnostic code.
- Assuming ReadyToRun or Native AOT is always faster. Symptom: startup improves but steady-state throughput does not change, or a Native AOT build fails on runtime code generation. Fix: measure startup and steady-state work separately, and remove or annotate reflection that the trimmer cannot see.
- Comparing raw CIL bytes between Debug and Release builds. Symptom: a byte-comparison test fails after a build setting changes. Fix: compare the behavior, or the opcode names you need, instead of the raw bytes.
- Keeping a reference to a type loaded in a collectible `AssemblyLoadContext`. Symptom: the assembly stays in memory after `Unload`. Fix: drop every reference to its types and objects, then let a collection run so the context can unload.
- Asserting exact JIT or GC counts in tests. Symptom: the test fails after a runtime update or a change in background activity. Fix: assert the change between two readings, as the JIT example does, instead of a fixed number.

## Mastery challenge

Explain how a virtual method call executes at runtime and inspect its generated machine code.
