# High-Performance C#

## Concept

Most slow C# code copies data or allocates memory more often than the work requires. The performance types in `System` and `System.Buffers` let code view and reuse memory without copying it. `Span<T>` and `ReadOnlySpan<T>` are views over a contiguous block of memory, such as an array, a stack buffer, or native memory. Span types are `ref struct` types, so they live only on the stack and cannot be stored in a class field or carried across an `await`. `Memory<T>` and `ReadOnlyMemory<T>` are views that can live on the managed heap, so code uses them when a slice must outlive the current method or cross an `await`.

Temporary buffers can come from the stack with `stackalloc`, or from a shared pool with `ArrayPool<T>` and `MemoryPool<T>`. Zero-allocation programming means that a hot path creates no objects and no arrays. The formatting and parsing methods on numeric types accept spans, which removes most of the string allocations in a typical parser.

Vector instructions, also called SIMD, process several values in one CPU instruction. The `System.Numerics` namespace provides the `Vector<T>` type, and `System.Runtime.Intrinsics` exposes the hardware instruction sets directly. The `Vector<T>` width depends on the processor, so code must read `Vector<T>.Count` instead of assuming a width. Pointers, fixed buffers, and native memory give direct access to memory, and P/Invoke calls functions in native libraries. Unsafe code requires the `AllowUnsafeBlocks` project setting. Microsoft documents spans, stack allocation, memory safety, unsafe code, and native interoperability as advanced C# concepts.

Measure before optimizing. BenchmarkDotNet runs a benchmark many times and reports the mean time and allocations, and a profiler shows where time goes. Cache locality also changes speed, because a loop that reads memory in order keeps the processor cache full of useful data. Every technique in this page trades readability, safety, or maintenance effort for speed, so each use case states its cost.

## Syntax

```text
Span<T> <name> = stackalloc T[<length>];
ReadOnlySpan<T> <name> = <array-or-string-expression>;
ref struct <type-name> { <members> }
ref readonly <return-type> <method-name>(<parameter-list>) { return ref <expression>; }
unsafe { <pointer-statements> }
```

`Span<T>` and `ReadOnlySpan<T>` are `ref struct` types, so a span cannot be a field of a class or a boxed value. The `stackalloc` expression allocates memory on the stack, and the memory is released when the method returns. A `ref readonly` return gives the caller a read-only reference to existing storage. Unsafe code, including pointer types and `fixed` statements, compiles only with `AllowUnsafeBlocks` enabled or inside an `unsafe` block.

## Use cases

### `Span<T>`

`Span<T>` gives read and write access to a contiguous region of memory. `AsSpan` on an array creates a span over a range of its elements without copying them. Writes through the span change the original array. Span types require .NET Core 2.1 or later, and this site targets .NET 10.

```csharp
int[] numbers = { 1, 2, 3, 4, 5, 6 };
Span<int> middle = numbers.AsSpan(2, 3);
middle[0] = 30;

Console.WriteLine($"Length: {middle.Length}");
Console.WriteLine(string.Join(", ", numbers));
```

**Expected output**

```text
Length: 3
1, 2, 30, 4, 5, 6
```

### `ReadOnlySpan<T>`

`ReadOnlySpan<T>` gives read-only access to memory, so the code cannot change the data. A string converts to `ReadOnlySpan<char>` without a copy. The slices in this example share the memory of the original string. Slicing with a range expression such as `text[..equals]` creates a new span without allocating a string.

```csharp
ReadOnlySpan<char> text = "key=value";
int equals = text.IndexOf('=');

ReadOnlySpan<char> key = text[..equals];
ReadOnlySpan<char> value = text[(equals + 1)..];

Console.WriteLine(key);
Console.WriteLine(value);
```

**Expected output**

```text
key
value
```

### `Memory<T>`

`Memory<T>` is a view that can be stored in a field and used after an `await`. The example passes a `Memory<int>` to an async method, which reads the values through `Span` after the `await`. A `Span<T>` local cannot appear in that position, because a span cannot live across an `await`. `Memory<T>` requires .NET Core 2.1 or later.

```csharp
Memory<int> scores = new int[] { 70, 85, 90 };
scores.Span[1] = 88;

int total = await SumLaterAsync(scores);
Console.WriteLine($"Total: {total}");

static async Task<int> SumLaterAsync(Memory<int> values)
{
    await Task.Yield();

    int sum = 0;
    foreach (int score in values.Span)
    {
        sum += score;
    }

    return sum;
}
```

**Expected output**

```text
Total: 248
```

### `ReadOnlyMemory<T>`

`ReadOnlyMemory<T>` is the read-only form of `Memory<T>`. It holds a slice of a string or array without copying it, and the `Span` property gives a `ReadOnlySpan<T>` for parsing. The example parses a two-digit field from the middle of a line. `ReadOnlyMemory<char>` works in async code and in fields, unlike `ReadOnlySpan<char>`.

```csharp
using System.Globalization;

ReadOnlyMemory<char> line = "name,42,city".AsMemory();
ReadOnlyMemory<char> field = line.Slice(5, 2);

Console.WriteLine($"Field: {field.Span.ToString()}");

int number = int.Parse(field.Span, CultureInfo.InvariantCulture);
Console.WriteLine($"Next value: {number + 1}");
```

**Expected output**

```text
Field: 42
Next value: 43
```

### `ref struct`

A `ref struct` is a struct that the compiler keeps on the stack. A `ref struct` can hold a `ReadOnlySpan<T>` field, which a normal struct cannot do. The compiler also prevents a `ref struct` from being boxed, captured by a lambda, or stored in a class. The `CsvCursor` type below walks through comma-separated fields without allocating a string for each field. Declaring a `ref struct` requires C# 7.2 (.NET Core 2.1).

```csharp
var cursor = new CsvCursor("alpha,beta,gamma");

while (cursor.TryReadField(out ReadOnlySpan<char> field))
{
    Console.WriteLine(field);
}

ref struct CsvCursor
{
    private ReadOnlySpan<char> _rest;

    public CsvCursor(ReadOnlySpan<char> text)
    {
        _rest = text;
    }

    public bool TryReadField(out ReadOnlySpan<char> field)
    {
        if (_rest.IsEmpty)
        {
            field = default;
            return false;
        }

        int comma = _rest.IndexOf(',');
        if (comma < 0)
        {
            field = _rest;
            _rest = default;
        }
        else
        {
            field = _rest[..comma];
            _rest = _rest[(comma + 1)..];
        }

        return true;
    }
}
```

**Expected output**

```text
alpha
beta
gamma
```

### `ref readonly`

A `ref readonly` return gives the caller a read-only reference to an existing element, so the caller avoids a copy and cannot write through the reference. The `ref readonly` local in the caller also stores the reference. Ref returns and `ref readonly` locals require C# 7.2 (.NET Core 2.1).

```csharp
int[] scores = { 72, 95, 88 };
ref readonly int best = ref FindBest(scores);

Console.WriteLine($"Best score: {best}");

static ref readonly int FindBest(int[] values)
{
    int index = 0;
    for (int i = 1; i < values.Length; i++)
    {
        if (values[i] > values[index])
        {
            index = i;
        }
    }

    return ref values[index];
}
```

**Expected output**

```text
Best score: 95
```

### `scoped`

The `scoped` modifier tells the compiler that a `ref struct` value does not escape its scope. The compiler then allows the value in places that it would otherwise reject. `scoped` on a parameter or a local requires C# 11 (.NET 7).

```csharp
int[] values = { 4, 8, 15 };
scoped ReadOnlySpan<int> view = values;

Console.WriteLine($"Sum: {Sum(view)}");

static int Sum(scoped ReadOnlySpan<int> items)
{
    int total = 0;
    foreach (int item in items)
    {
        total += item;
    }

    return total;
}
```

**Expected output**

```text
Sum: 27
```

### `stackalloc`

`stackalloc` allocates a block on the stack, and the block is released when the method returns. Assigning the result to a `Span<T>` avoids the `unsafe` keyword. Stack blocks are fast, but the stack has a fixed size, so `stackalloc` suits small buffers, usually a few kilobytes at most.

```csharp
Span<int> squares = stackalloc int[5];
for (int i = 0; i < squares.Length; i++)
{
    squares[i] = i * i;
}

int sum = 0;
foreach (int square in squares)
{
    sum += square;
}

Console.WriteLine($"Sum of squares: {sum}");
```

**Expected output**

```text
Sum of squares: 30
```

### `ArrayPool<T>`

`ArrayPool<T>.Shared` rents arrays from a shared pool and reuses them after `Return`. `Rent` can return an array larger than the requested length, so the code must use only the elements it needs. The `finally` block returns the array even when an exception occurs. Clearing the array on return keeps old data from reaching the next caller.

```csharp
using System.Buffers;

int[] buffer = ArrayPool<int>.Shared.Rent(1024);
try
{
    for (int i = 0; i < 10; i++)
    {
        buffer[i] = i;
    }

    Console.WriteLine($"Rented at least 1024 elements: {buffer.Length >= 1024}");
    Console.WriteLine($"Sum of first ten: {SumFirstTen(buffer)}");
}
finally
{
    ArrayPool<int>.Shared.Return(buffer, clearArray: true);
}

static int SumFirstTen(int[] values)
{
    int sum = 0;
    for (int i = 0; i < 10; i++)
    {
        sum += values[i];
    }

    return sum;
}
```

**Expected output**

```text
Rented at least 1024 elements: True
Sum of first ten: 45
```

### `MemoryPool<T>`

`MemoryPool<T>.Shared` rents an `IMemoryOwner<T>`, which owns a block of memory. Disposing the owner returns the block to the pool. The `using` declaration makes the return automatic at the end of the scope. `MemoryPool<T>` works with `Memory<T>`, so the rented block can be passed to async code.

```csharp
using System.Buffers;

using IMemoryOwner<byte> owner = MemoryPool<byte>.Shared.Rent(256);
Memory<byte> memory = owner.Memory;

Span<byte> span = memory.Span;
span[0] = 7;
span[1] = 8;

Console.WriteLine($"Rented at least 256 bytes: {memory.Length >= 256}");
Console.WriteLine($"First bytes: {span[0]} {span[1]}");
```

**Expected output**

```text
Rented at least 256 bytes: True
First bytes: 7 8
```

### Zero-allocation programming

Zero-allocation code writes into a caller-provided or stack buffer and avoids creating intermediate strings. `TryFormat` writes a number into a `Span<char>`, and `TryParse` reads the number back from a `ReadOnlySpan<char>`. The example creates no strings, because `Console.WriteLine` accepts a span directly.

```csharp
using System.Globalization;

Span<char> buffer = stackalloc char[16];
int value = 12345;

bool formatted = value.TryFormat(buffer, out int written, default, CultureInfo.InvariantCulture);
Console.WriteLine($"Formatted: {formatted}");
Console.WriteLine(buffer[..written]);

bool parsed = int.TryParse(buffer[..written], NumberStyles.Integer, CultureInfo.InvariantCulture, out int result);
Console.WriteLine($"Parsed: {parsed}");
Console.WriteLine($"Value plus one: {result + 1}");
```

**Expected output**

```text
Formatted: True
12345
Parsed: True
Value plus one: 12346
```

### SIMD

SIMD code loads several values into a vector and adds them in one instruction. `Vector<T>` uses the widest vector the processor supports, and `Vector<T>.Count` gives the number of lanes. The loop below adds full vectors, then adds the remaining values one at a time. The total is the same on every processor, but the number of vector operations depends on the hardware.

```csharp
using System.Numerics;

int[] numbers = new int[1000];
for (int i = 0; i < numbers.Length; i++)
{
    numbers[i] = i;
}

Console.WriteLine($"Sum: {SumVectorized(numbers)}");

static int SumVectorized(ReadOnlySpan<int> values)
{
    int width = Vector<int>.Count;
    Vector<int> total = Vector<int>.Zero;
    int i = 0;

    for (; i <= values.Length - width; i += width)
    {
        total += new Vector<int>(values.Slice(i, width));
    }

    int sum = 0;
    for (int lane = 0; lane < width; lane++)
    {
        sum += total[lane];
    }

    for (; i < values.Length; i++)
    {
        sum += values[i];
    }

    return sum;
}
```

**Expected output**

```text
Sum: 499500
```

### Vectorization

The .NET libraries vectorize many span methods for primitive types. `MemoryExtensions.IndexOf` on a `Span<int>` uses vector instructions internally, so calling it is usually faster than a hand-written loop over the same data. Both methods below return the same index. The library selects the vector path internally, so the calling code needs no fallback.

```csharp
var data = new int[10_000];
data[9_999] = 42;

int manual = -1;
for (int i = 0; i < data.Length; i++)
{
    if (data[i] == 42)
    {
        manual = i;
        break;
    }
}

int vectorized = data.AsSpan().IndexOf(42);

Console.WriteLine($"Manual loop: {manual}");
Console.WriteLine($"Span IndexOf: {vectorized}");
```

**Expected output**

```text
Manual loop: 9999
Span IndexOf: 9999
```

### `System.Numerics`

`System.Numerics` contains numeric types such as `BigInteger` and `Complex`. `BigInteger` stores integers of any size, which removes overflow for large results but costs more memory and time than `int` or `long`. `GetBitLength` returns the number of bits needed to store the value without the sign.

```csharp
using System.Globalization;
using System.Numerics;

BigInteger value = BigInteger.Pow(2, 100);
Console.WriteLine(value);
Console.WriteLine($"Bit length: {value.GetBitLength()}");

var z = new Complex(3, 4);
Console.WriteLine($"Magnitude: {z.Magnitude.ToString(CultureInfo.InvariantCulture)}");
```

**Expected output**

```text
1267650600228229401496703205376
Bit length: 101
Magnitude: 5
```

### Unsafe code

Unsafe code lets the program use pointers, which bypass the bounds checks and type checks that the runtime normally enforces. The compiler accepts an `unsafe` block only when the project enables unsafe code. Each write through a pointer must target memory that the program owns and that stays valid.

Requires `<AllowUnsafeBlocks>true</AllowUnsafeBlocks>` in the project file.
```csharp
int value = 5;

unsafe
{
    int* pointer = &value;
    *pointer = 7;
}

Console.WriteLine($"Value after write through pointer: {value}");
```

**Expected output**

```text
Value after write through pointer: 7
```

### Pointers

A pointer holds the address of a value. A `fixed` statement pins a managed array so the garbage collector does not move it while the pointer is in use. Pointer arithmetic moves the pointer by element size, so `p + 2` points to the third `int`. The writes through the pointer change the array.

Requires `<AllowUnsafeBlocks>true</AllowUnsafeBlocks>` in the project file.
```csharp
int[] numbers = { 10, 20, 30, 40 };

unsafe
{
    fixed (int* p = numbers)
    {
        int* third = p + 2;
        Console.WriteLine(*third);
        *(p + 1) = 99;
    }
}

Console.WriteLine(string.Join(" ", numbers));
```

**Expected output**

```text
30
10 99 30 40
```

### Fixed buffers

A fixed buffer is an array stored inline in a struct. The `fixed` keyword in a struct declaration reserves the elements in the struct's memory, so the struct has no separate heap array. Fixed buffers are available only in `unsafe` code, and the element type must be a primitive type.

Requires `<AllowUnsafeBlocks>true</AllowUnsafeBlocks>` in the project file.
```csharp
unsafe
{
    var pixels = new Pixels();
    for (int i = 0; i < 4; i++)
    {
        pixels.Data[i] = (byte)(i * 10);
    }

    Console.WriteLine(pixels.Data[3]);
}

unsafe struct Pixels
{
    public fixed byte Data[4];
}
```

**Expected output**

```text
30
```

### Native memory

`NativeMemory` allocates memory outside the managed heap, so the garbage collector never moves or scans it. The program must free the memory with `NativeMemory.Free`, and a `try`/`finally` block makes that happen even after an exception. `AllocZeroed` returns memory that starts with every byte set to zero.

Requires `<AllowUnsafeBlocks>true</AllowUnsafeBlocks>` in the project file.
```csharp
using System.Runtime.InteropServices;

unsafe
{
    int count = 4;
    int* buffer = (int*)NativeMemory.AllocZeroed((nuint)count, (nuint)sizeof(int));

    try
    {
        for (int i = 0; i < count; i++)
        {
            buffer[i] = (i + 1) * 5;
        }

        int total = 0;
        for (int i = 0; i < count; i++)
        {
            total += buffer[i];
        }

        Console.WriteLine(total);
    }
    finally
    {
        NativeMemory.Free(buffer);
    }
}
```

**Expected output**

```text
50
```

### P/Invoke

P/Invoke calls a function that a native library exports. The `LibraryImport` attribute, available from .NET 7, generates the marshaling code at compile time. This example calls `MulDiv` from `kernel32.dll`, which computes `number * numerator / denominator` with 64-bit intermediate precision. The example runs only on Windows.

Requires Windows, because the example imports `kernel32.dll`.
```csharp
using System.Runtime.InteropServices;

Console.WriteLine(NativeMethods.MulDiv(1000, 3, 4));

static partial class NativeMethods
{
    [LibraryImport("kernel32.dll")]
    public static partial int MulDiv(int number, int numerator, int denominator);
}
```

**Expected output**

```text
750
```

### Hardware intrinsics

Hardware intrinsics expose CPU instructions such as SSE2 and AVX as methods. Check `Sse2.IsSupported` before using an instruction set, and provide a fallback path for processors that lack it. Both paths below produce the same values, so the output does not depend on the processor. The `Vector128` type is available from .NET Core 3.0.

```csharp
using System.Runtime.Intrinsics;
using System.Runtime.Intrinsics.X86;

Vector128<int> a = Vector128.Create(1, 2, 3, 4);
Vector128<int> doubled;

if (Sse2.IsSupported)
{
    doubled = Sse2.Add(a, a);
}
else
{
    doubled = Vector128.Add(a, a);
}

var values = new List<int>();
for (int i = 0; i < 4; i++)
{
    values.Add(doubled.GetElement(i));
}

Console.WriteLine(string.Join(" ", values));
```

**Expected output**

```text
2 4 6 8
```

### BenchmarkDotNet

BenchmarkDotNet measures a method many times, reports the mean time, and reports allocated bytes when `MemoryDiagnoser` is applied. Each `Benchmark` method is measured separately, and `Baseline = true` marks the method that the other results compare against. The example compares splitting a line into strings with counting the fields of a span. `Split` on spans requires .NET 9 or later. The expected output shows only the line that starts the summary, because the timing and allocation values change from machine to machine.

Requires NuGet package `BenchmarkDotNet` version 0.15.8. Requires Release build (dotnet run -c Release). Output is not diffed: the summary table depends on the machine that runs it.
```csharp
using BenchmarkDotNet.Attributes;
using BenchmarkDotNet.Running;

BenchmarkRunner.Run<CsvFieldBenchmarks>();

[MemoryDiagnoser]
public class CsvFieldBenchmarks
{
    private const string Line = "id,name,email,city,country";

    [Benchmark(Baseline = true)]
    public int SplitWithString()
    {
        return Line.Split(',').Length;
    }

    [Benchmark]
    public int CountWithSpan()
    {
        int count = 0;
        foreach (Range field in Line.AsSpan().Split(','))
        {
            count++;
        }

        return count;
    }
}
```

**Expected output**

```text
// * Summary *
```

### Profiling

A profiler shows where a program spends time and memory. This example uses the allocation counter as a small profiler. It measures the bytes allocated by a loop over an array, which allocates nothing, and by `string.Join`, which allocates a new string. For production systems, use `dotnet-counters`, `dotnet-trace`, or the profiler in Visual Studio to find hot paths.

```csharp
int[] samples = Enumerable.Range(1, 1_000).ToArray();

long before = GC.GetAllocatedBytesForCurrentThread();
long total = 0;
foreach (int sample in samples)
{
    total += sample * 2L;
}

long loopBytes = GC.GetAllocatedBytesForCurrentThread() - before;

before = GC.GetAllocatedBytesForCurrentThread();
string text = string.Join(",", samples);
long joinBytes = GC.GetAllocatedBytesForCurrentThread() - before;

Console.WriteLine($"Loop total: {total}");
Console.WriteLine($"Loop allocated no bytes: {loopBytes == 0}");
Console.WriteLine($"Join allocated bytes: {joinBytes > 0}");
Console.WriteLine($"Joined length: {text.Length}");
```

**Expected output**

```text
Loop total: 1001000
Loop allocated no bytes: True
Join allocated bytes: True
Joined length: 3892
```

### Cache locality

The processor loads memory in cache lines, so reading a two-dimensional array in row-major order, which matches the memory layout in C#, uses each loaded line fully. Reading the same array column by column touches a different cache line on almost every access, which is slower for large arrays. Both loops below produce the same sum, and the order of the reads is the only difference.

```csharp
const int size = 1000;
int[,] grid = new int[size, size];

for (int r = 0; r < size; r++)
{
    for (int c = 0; c < size; c++)
    {
        grid[r, c] = (r + c) % 7;
    }
}

long rowMajor = 0;
for (int r = 0; r < size; r++)
{
    for (int c = 0; c < size; c++)
    {
        rowMajor += grid[r, c];
    }
}

long columnMajor = 0;
for (int c = 0; c < size; c++)
{
    for (int r = 0; r < size; r++)
    {
        columnMajor += grid[r, c];
    }
}

Console.WriteLine($"Same sum: {rowMajor == columnMajor}");
Console.WriteLine($"Total: {rowMajor}");
```

**Expected output**

```text
Same sum: True
Total: 3000002
```

### Performance tradeoffs

Each faster approach costs something. The span version avoids the array and the string allocations, but its fields are valid only while the source string exists, and a `Span<T>` cannot be stored in a list. The `string[]` version is simpler, safe to keep, and easy to test, but it allocates. Choose the span version on a hot path that a profiler has confirmed, and choose the simpler version everywhere else.

```csharp
string line = "red,green,blue";

string[] fields = line.Split(',');
Console.WriteLine($"Split into strings: {fields.Length} fields, first is {fields[0]}");

int spanCount = 0;
foreach (Range field in line.AsSpan().Split(','))
{
    spanCount++;
}

Console.WriteLine($"Split into spans: {spanCount} fields");
```

**Expected output**

```text
Split into strings: 3 fields, first is red
Split into spans: 3 fields
```

## Common pitfalls

- Storing a `Span<T>` or `ReadOnlySpan<T>` in a class field. The compiler rejects the field with error CS8345, because a span can only live on the stack. Store a `Memory<T>` or `ReadOnlyMemory<T>` instead, and call `.Span` where the data is used.
- Using a span after an `await`. A span cannot stay alive across an `await`, so the compiler rejects the method. Pass a `Memory<T>` into the async method, and create the span inside the method after the `await`.
- Returning a span that points to stack memory. The compiler rejects a span that refers to a `stackalloc` buffer when the method returns it. Return an array or a `Memory<T>` that the caller owns.
- Allocating a large block with `stackalloc`. A block larger than the thread's stack limit crashes the process with a stack overflow, and no exception is catchable. Keep stack buffers to a few kilobytes, and rent larger buffers from `ArrayPool<T>`.
- Using an array after `ArrayPool<T>.Shared.Return`. Another caller can rent the same array and overwrite the data, so the program reads wrong values that change from run to run. Stop using the array before the `Return` call.
- Forgetting to return a rented array. The pool then allocates a new array for each `Rent`, which removes the benefit of pooling. Return the array in a `finally` block.
- Compiling unsafe code without `AllowUnsafeBlocks`. The compiler reports error CS0227 for pointer types and `unsafe` blocks. Add `<AllowUnsafeBlocks>true</AllowUnsafeBlocks>` to the project file.
- Keeping a pointer after its `fixed` block ends. The garbage collector can move the array after the block, so the pointer refers to memory that the array no longer uses. Use the pointer only inside the `fixed` block.
- Assuming a fixed vector width. Code that hard-codes four `int` lanes gives wrong results on processors with a different width, and it skips the remaining elements. Use `Vector<T>.Count` for the loop step, as the SIMD example does.
- Forgetting `NativeMemory.Free`. The native memory stays allocated until the process exits, which leaks memory in a long-running service. Free the block in a `finally` block or wrap it in a `SafeHandle`.
- Declaring a P/Invoke signature that does not match the native function. The call can corrupt the stack or crash the process, and the error appears only at run time. Check the parameter types and calling convention against the native documentation.
- Benchmarking in a Debug build. The Debug build disables optimizations, so the timings do not represent production code. Run BenchmarkDotNet with `dotnet run -c Release`, which the library requires.
- Optimizing code that a profiler does not show as slow. The change adds complexity and the program time stays the same. Measure with a profiler or BenchmarkDotNet first, and change only the code that dominates the time.

## Mastery challenge

Build a high-performance CSV parser using spans and benchmark it against a conventional implementation.
