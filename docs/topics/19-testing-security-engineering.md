# Testing and Security Engineering

## Concept
A test states what the code must do. A test suite lets you change code and get evidence that the behavior still holds. In .NET, xUnit, NUnit, and MSTest are the common test frameworks, and `dotnet test` runs all three. If you know pytest, xUnit maps closely: `[Fact]` marks a test function, and `[Theory]` with `[InlineData]` plays the role of `@pytest.mark.parametrize`. Each test should check one observable result, and each test should create its own objects so that test order does not matter.

Test types form a pyramid by cost and scope. Many fast unit tests check single classes. Fewer integration tests check a class against real dependencies such as a database or a file. A few end-to-end tests run the whole system through its public interface. Load, stress, and benchmark tests are a different kind of check. They measure how the system behaves under volume and how fast a code path runs, so they answer capacity questions instead of correctness questions.

Security engineering starts from the assumption that input is hostile. Validate input at the boundary, encode output for its destination, use parameterized queries, check authorization on every request, and keep secrets out of source code. The OWASP Top 10 lists the most common categories of failure. You test security the same way you test behavior: write the attack as a test case and assert that the system rejects it.

Cryptography, supply-chain controls, and threat modeling complete the picture. Use the cryptography classes in the .NET base class library and never write your own algorithms. Threat modeling finds design flaws before code exists, and dependency auditing finds known vulnerabilities in packages your application pulls in.

## Syntax
```text
[Fact]
public void <test-name>()

[Theory]
[InlineData(<argument-1>, <argument-2>)]
public void <test-name>(<type-1> <parameter-1>, <type-2> <parameter-2>)
```
`[Fact]` marks a test method that takes no parameters. `[Theory]` marks a test method that runs once for each `[InlineData]` attribute. The test class is a public class, and xUnit creates a new instance of it for each test. The `Assert` class provides the checks, and a failed check fails only the test that contains it. Test methods must be `void` or return `Task` when they await asynchronous code.

## Use cases

### Unit testing (xUnit, NUnit, MSTest)
A unit test checks one class or method in isolation. This example uses xUnit, the framework in the default `dotnet new xunit` template. The equivalent NUnit attributes are `[Test]` and `[TestCase]`, and the MSTest attributes are `[TestMethod]` and `[DataRow]`. The example imports `Xunit` explicitly.

Requires xUnit test project (dotnet new xunit).
```csharp
using Xunit;

public static class PriceCalculator
{
    public static decimal ApplyDiscount(decimal price, int percent)
    {
        if (percent < 0 || percent > 100)
        {
            throw new ArgumentOutOfRangeException(nameof(percent), "Percent must be between 0 and 100.");
        }

        return price - price * percent / 100m;
    }
}

public class PriceCalculatorTests
{
    [Fact]
    public void ZeroPercentKeepsPrice()
    {
        Assert.Equal(50m, PriceCalculator.ApplyDiscount(50m, 0));
    }

    [Theory]
    [InlineData(100, 10, 90)]
    [InlineData(80, 25, 60)]
    public void DiscountReducesPrice(decimal price, int percent, decimal expected)
    {
        Assert.Equal(expected, PriceCalculator.ApplyDiscount(price, percent));
    }

    [Fact]
    public void PercentAboveHundredThrows()
    {
        Assert.Throws<ArgumentOutOfRangeException>(() => PriceCalculator.ApplyDiscount(10m, 101));
    }
}
```

**Expected output**

```text
Passed!  - Failed:     0, Passed:     4, Skipped:     0, Total:     4
```

### Mocking
A mock is a test double that records calls and returns values you configure. This example uses the NSubstitute library to replace an `IPaymentGateway` dependency, so the test checks that `CheckoutService` calls the gateway with the right arguments and returns the right result. `Substitute.For<T>()` creates the mock, `Returns` sets its return value, and `Received` checks the calls it recorded.

Requires xUnit test project (dotnet new xunit) and NuGet package `NSubstitute` version 5.3.0.
```csharp
using NSubstitute;
using Xunit;

public interface IPaymentGateway
{
    bool Charge(string customerId, decimal amount);
}

public class CheckoutService
{
    private readonly IPaymentGateway _gateway;

    public CheckoutService(IPaymentGateway gateway)
    {
        _gateway = gateway;
    }

    public string Checkout(string customerId, decimal amount)
    {
        return _gateway.Charge(customerId, amount) ? "Paid" : "Declined";
    }
}

public class CheckoutServiceTests
{
    [Fact]
    public void ReturnsPaidWhenGatewayAccepts()
    {
        var gateway = Substitute.For<IPaymentGateway>();
        gateway.Charge("cust-1", 25m).Returns(true);
        var service = new CheckoutService(gateway);

        string result = service.Checkout("cust-1", 25m);

        Assert.Equal("Paid", result);
        gateway.Received(1).Charge("cust-1", 25m);
    }
}
```

**Expected output**

```text
Passed!  - Failed:     0, Passed:     1, Skipped:     0, Total:     1
```

### Test doubles
A test double replaces a real dependency. A stub returns fixed values, a spy records what it receives, a fake has working but simplified behavior, and a dummy only fills a parameter. This example writes a stub for the clock and a spy for the email sender by hand, so it needs no mocking library. The `Dictionary` and `List` types are in the implicit `System.Collections.Generic` namespace.

Requires xUnit test project (dotnet new xunit).
```csharp
using Xunit;

public interface IClock
{
    DateTime UtcNow { get; }
}

public interface IEmailSender
{
    void Send(string to, string body);
}

// Stub: always returns the time the test sets.
public sealed class StubClock : IClock
{
    private readonly DateTime _now;

    public StubClock(DateTime now)
    {
        _now = now;
    }

    public DateTime UtcNow => _now;
}

// Spy: records every recipient it receives.
public sealed class SpyEmailSender : IEmailSender
{
    public List<string> Recipients { get; } = new();

    public void Send(string to, string body)
    {
        Recipients.Add(to);
    }
}

public sealed class OverdueReminder
{
    private readonly IClock _clock;
    private readonly IEmailSender _email;

    public OverdueReminder(IClock clock, IEmailSender email)
    {
        _clock = clock;
        _email = email;
    }

    public bool SendIfOverdue(string customer, DateTime dueUtc)
    {
        if (_clock.UtcNow <= dueUtc)
        {
            return false;
        }

        _email.Send(customer, "Your invoice is overdue.");
        return true;
    }
}

public class OverdueReminderTests
{
    [Fact]
    public void SendsReminderAfterDueDate()
    {
        var clock = new StubClock(new DateTime(2025, 3, 10, 0, 0, 0, DateTimeKind.Utc));
        var spy = new SpyEmailSender();
        var reminder = new OverdueReminder(clock, spy);

        bool sent = reminder.SendIfOverdue("a@example.com", new DateTime(2025, 3, 9, 0, 0, 0, DateTimeKind.Utc));

        Assert.True(sent);
        Assert.Equal(new[] { "a@example.com" }, spy.Recipients);
    }

    [Fact]
    public void DoesNotSendBeforeDueDate()
    {
        var clock = new StubClock(new DateTime(2025, 3, 8, 0, 0, 0, DateTimeKind.Utc));
        var spy = new SpyEmailSender();
        var reminder = new OverdueReminder(clock, spy);

        bool sent = reminder.SendIfOverdue("a@example.com", new DateTime(2025, 3, 9, 0, 0, 0, DateTimeKind.Utc));

        Assert.False(sent);
        Assert.Empty(spy.Recipients);
    }
}
```

**Expected output**

```text
Passed!  - Failed:     0, Passed:     2, Skipped:     0, Total:     2
```

### Integration testing
An integration test runs a component against a real dependency, here the file system, instead of a double. The repository below saves and loads customers as JSON. The test writes to a temporary file under `Path.GetTempPath()` and deletes it in `Dispose`, which xUnit calls after each test. The `Dispose` method implements `IDisposable`, so xUnit runs it after the test method finishes.

Requires xUnit test project (dotnet new xunit).
```csharp
using System.Text.Json;
using Xunit;

public sealed record Customer(int Id, string Name);

public sealed class JsonCustomerRepository
{
    private readonly string _path;

    public JsonCustomerRepository(string path)
    {
        _path = path;
    }

    public void Save(IEnumerable<Customer> customers)
    {
        File.WriteAllText(_path, JsonSerializer.Serialize(customers));
    }

    public List<Customer> Load()
    {
        if (!File.Exists(_path))
        {
            return new List<Customer>();
        }

        string json = File.ReadAllText(_path);
        return JsonSerializer.Deserialize<List<Customer>>(json) ?? new List<Customer>();
    }
}

public class JsonCustomerRepositoryTests : IDisposable
{
    private readonly string _path = Path.Combine(Path.GetTempPath(), $"customers-{Guid.NewGuid():N}.json");

    [Fact]
    public void SavedCustomersAreLoadedFromDisk()
    {
        var repository = new JsonCustomerRepository(_path);
        repository.Save(new[] { new Customer(1, "Ada"), new Customer(2, "Grace") });

        List<Customer> loaded = new JsonCustomerRepository(_path).Load();

        Assert.Equal(2, loaded.Count);
        Assert.Equal("Grace", loaded[1].Name);
    }

    public void Dispose()
    {
        if (File.Exists(_path))
        {
            File.Delete(_path);
        }
    }
}
```

**Expected output**

```text
Passed!  - Failed:     0, Passed:     1, Skipped:     0, Total:     1
```

### End-to-end testing
An end-to-end test sends a real HTTP request through the full request pipeline and checks the response. This example builds a small ASP.NET Core host in memory with `UseTestServer`, so the request uses the HTTP stack without opening a network port. A test against a running browser needs a tool such as Playwright, which is outside this example. The `UseTestServer` and `GetTestClient` methods come from the `Microsoft.AspNetCore.TestHost` package.

Requires xUnit test project (dotnet new xunit) and NuGet package `Microsoft.AspNetCore.TestHost` version 10.0.0.
```csharp
using System.Net;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.TestHost;
using Microsoft.Extensions.Hosting;
using Xunit;

public class HealthEndpointTests
{
    [Fact]
    public async Task HealthEndpointReturnsHealthyStatus()
    {
        using IHost host = new HostBuilder()
            .ConfigureWebHost(web => web
                .UseTestServer()
                .Configure(app => app.Run(context =>
                {
                    context.Response.ContentType = "application/json";
                    return context.Response.WriteAsync("{\"status\":\"Healthy\"}");
                })))
            .Start();

        using HttpClient client = host.GetTestClient();
        HttpResponseMessage response = await client.GetAsync("/health");
        string body = await response.Content.ReadAsStringAsync();

        Assert.Equal(HttpStatusCode.OK, response.StatusCode);
        Assert.Equal("{\"status\":\"Healthy\"}", body);
    }
}
```

**Expected output**

```text
Passed!  - Failed:     0, Passed:     1, Skipped:     0, Total:     1
```

### Contract testing
A contract test checks that a producer's response has the fields and JSON types that a consumer depends on. This example stores the consumer's expectations as a dictionary and checks a serialized `OrderSummary` against it. The check fails when a producer renames a field or changes its type, even when the rest of the response still works. `System.Text.Json` is part of the base class library, so this example needs no package.

Requires xUnit test project (dotnet new xunit).
```csharp
using System.Text.Json;
using System.Text.Json.Nodes;
using Xunit;

public sealed record OrderSummary(int Id, string Status, decimal Total);

public class OrderSummaryContractTests
{
    // The consumer depends on these fields and JSON types.
    private static readonly Dictionary<string, JsonValueKind> ConsumerContract = new()
    {
        ["id"] = JsonValueKind.Number,
        ["status"] = JsonValueKind.String,
        ["total"] = JsonValueKind.Number,
    };

    [Fact]
    public void ProducerResponseMatchesConsumerContract()
    {
        string json = JsonSerializer.Serialize(
            new OrderSummary(7, "Shipped", 42.50m),
            new JsonSerializerOptions(JsonSerializerDefaults.Web));
        JsonObject node = JsonNode.Parse(json)!.AsObject();

        foreach (KeyValuePair<string, JsonValueKind> field in ConsumerContract)
        {
            Assert.True(node.TryGetPropertyValue(field.Key, out JsonNode? value), $"Missing field {field.Key}");
            Assert.Equal(field.Value, value!.GetValueKind());
        }
    }
}
```

**Expected output**

```text
Passed!  - Failed:     0, Passed:     1, Skipped:     0, Total:     1
```

### Property-based testing
A property-based test states a rule that must hold for every input, then checks the rule against many generated inputs. The FsCheck library automates generation and shrinking of failing inputs. This example writes the generator by hand with a fixed seed, so every run checks the same 1,000 lists and any failure can be reproduced. The property is that reversing a list twice returns the original list.

Requires xUnit test project (dotnet new xunit).
```csharp
using Xunit;

public static class ListTools
{
    public static List<T> Reverse<T>(IReadOnlyList<T> items)
    {
        var result = new List<T>(items.Count);
        for (int i = items.Count - 1; i >= 0; i--)
        {
            result.Add(items[i]);
        }

        return result;
    }
}

public class ReverseProperties
{
    [Fact]
    public void ReversingTwiceReturnsOriginalList()
    {
        // A fixed seed makes every run check the same inputs.
        var random = new Random(12345);

        for (int run = 0; run < 1000; run++)
        {
            int[] input = Enumerable.Range(0, random.Next(0, 50))
                .Select(_ => random.Next(-1000, 1000))
                .ToArray();

            List<int> twice = ListTools.Reverse(ListTools.Reverse(input));

            Assert.Equal(input, twice);
        }
    }
}
```

**Expected output**

```text
Passed!  - Failed:     0, Passed:     1, Skipped:     0, Total:     1
```

### Mutation testing
Mutation testing changes the code under test in small ways, such as replacing `>=` with `>`, and then checks whether the tests fail. A surviving mutant shows a behavior that no test checks. Stryker.NET (`dotnet tool install -g dotnet-stryker`) automates this for .NET projects. This console example applies one mutant by hand, so you can see why a test suite must include the boundary value. The `Kills` local function returns true when the original and the mutant disagree on at least one input.

```csharp
Func<int, bool> original = age => age >= 18;
Func<int, bool> mutant = age => age > 18;

int[] weakSuite = { 25, 10 };
int[] strongSuite = { 25, 10, 18 };

Console.WriteLine($"Weak suite kills mutant: {Kills(weakSuite)}");
Console.WriteLine($"Strong suite kills mutant: {Kills(strongSuite)}");

bool Kills(int[] ages)
{
    foreach (int age in ages)
    {
        if (original(age) != mutant(age))
        {
            return true;
        }
    }

    return false;
}
```

**Expected output**

```text
Weak suite kills mutant: False
Strong suite kills mutant: True
```

### Load testing
A load test sends an expected amount of traffic to a running service and records latency and error rates. The `hey` tool sends HTTP requests from the command line. The command below sends 10,000 requests with 100 concurrent workers to a local API, and the status code distribution shows whether the service handled all of them. Output is not diffed: latency and throughput depend on the machine and the network.

Requires `hey` version 0.1.4 on the PATH and a running ASP.NET Core API at `http://localhost:5000/api/orders`. Output is not diffed: latency and throughput depend on the machine and the network.
```bash
hey -n 10000 -c 100 http://localhost:5000/api/orders
```

**Expected output**

```text
Status code distribution:
  [200]	10000 responses
```

### Stress testing
A stress test drives a system past its limits to find out how it fails. Good behavior under overload means that the system rejects extra work quickly and keeps serving the requests it accepted. This console example models a service with 10 slots. Fifty callers arrive at once, and the slots are held until every caller has been decided. The output shows that exactly 10 callers get a slot and 40 are rejected. The example uses `Thread` objects, not the thread pool, so blocked callers do not starve the pool.

```csharp
var slots = new SemaphoreSlim(10, 10);
var gate = new ManualResetEventSlim(false);
int accepted = 0;
int rejected = 0;
var callers = new List<Thread>();

for (int i = 0; i < 50; i++)
{
    var caller = new Thread(() =>
    {
        if (slots.Wait(0))
        {
            Interlocked.Increment(ref accepted);
            gate.Wait();
            slots.Release();
        }
        else
        {
            Interlocked.Increment(ref rejected);
        }
    });
    callers.Add(caller);
    caller.Start();
}

while (Volatile.Read(ref accepted) + Volatile.Read(ref rejected) < 50)
{
    Thread.Sleep(1);
}

gate.Set();

foreach (Thread caller in callers)
{
    caller.Join();
}

Console.WriteLine($"Accepted: {accepted}");
Console.WriteLine($"Rejected: {rejected}");
```

**Expected output**

```text
Accepted: 10
Rejected: 40
```

### Benchmark testing
A benchmark test measures how fast one code path runs and how much it allocates, so you can detect regressions. BenchmarkDotNet runs each method many times, controls warm-up, and reports the mean, error, and allocations. Run benchmarks in Release mode, because Debug builds distort the results. BenchmarkDotNet looks for the project in the current directory, so run `dotnet run -c Release` from the project folder. The timing columns depend on the machine, so the Expected output shows only the table header.

Requires Release build (dotnet run -c Release) and NuGet package `BenchmarkDotNet` version 0.15.8. Output is not diffed: BenchmarkDotNet tables depend on the machine.
```csharp
using System.Text;
using BenchmarkDotNet.Attributes;
using BenchmarkDotNet.Running;

BenchmarkRunner.Run<JoinBenchmarks>();

[MemoryDiagnoser]
public class JoinBenchmarks
{
    private readonly string[] _words = Enumerable.Repeat("order", 100).ToArray();

    [Benchmark(Baseline = true)]
    public string Concatenate()
    {
        string result = string.Empty;
        foreach (string word in _words)
        {
            result += word;
        }

        return result;
    }

    [Benchmark]
    public string StringBuilderJoin()
    {
        var builder = new StringBuilder();
        foreach (string word in _words)
        {
            builder.Append(word);
        }

        return builder.ToString();
    }
}
```

**Expected output**

```text
| Method            | Mean       | Error     | StdDev    | Median     | Ratio | RatioSD | Gen0   | Gen1   | Allocated | Alloc Ratio |
```

### Testcontainers
Testcontainers starts a throwaway Docker container for a test and removes it afterward. This example starts a PostgreSQL container, opens a connection with the Npgsql driver, and runs a query. The test uses a real database engine, so it catches SQL dialect and driver problems that a fake cannot. The example needs a running Docker Engine. The current Testcontainers release depends on SSH.NET, which has an open high severity advisory, so NuGet audit prints NU1903 warnings and this block cannot build with `-warnaserror`.

Requires NuGet packages `Testcontainers.PostgreSql` version 4.6.0 and `Npgsql` version 9.0.3, and a running Docker Engine. Output is not diffed: the example depends on the local Docker daemon.
```csharp
using Npgsql;
using Testcontainers.PostgreSql;

await using var postgres = new PostgreSqlBuilder().Build();
await postgres.StartAsync();

await using var connection = new NpgsqlConnection(postgres.GetConnectionString());
await connection.OpenAsync();

await using var command = new NpgsqlCommand("SELECT 1 + 1", connection);
object? result = await command.ExecuteScalarAsync();

Console.WriteLine($"Database answered: {result}");
```

**Expected output**

```text
Database answered: 2
```

### TDD
Test-driven development writes a failing test first, then the smallest code that makes it pass, then refactors while the tests stay green. The file below shows the end state of one cycle for a `StringCalculator.Add` method. In the red step, the two tests fail because `Add` does not exist yet. In the green step, the implementation below makes both pass. The comments mark the steps.

Requires xUnit test project (dotnet new xunit).
```csharp
using System.Globalization;
using Xunit;

// Red: these tests are written before StringCalculator exists and fail.
public class StringCalculatorTests
{
    [Fact]
    public void EmptyStringReturnsZero()
    {
        Assert.Equal(0, StringCalculator.Add(""));
    }

    [Fact]
    public void CommaSeparatedNumbersAreSummed()
    {
        Assert.Equal(6, StringCalculator.Add("1,2,3"));
    }
}

// Green: the smallest implementation that passes both tests.
public static class StringCalculator
{
    public static int Add(string numbers)
    {
        if (string.IsNullOrEmpty(numbers))
        {
            return 0;
        }

        return numbers.Split(',').Sum(part => int.Parse(part, CultureInfo.InvariantCulture));
    }
}
```

**Expected output**

```text
Passed!  - Failed:     0, Passed:     2, Skipped:     0, Total:     2
```

### BDD
Behavior-driven development writes test names and steps in the form Given, When, Then. Each scenario describes a behavior that a business person can read. Reqnroll and SpecFlow read Gherkin feature files and bind them to C# step methods. This example keeps the Given, When, and Then structure in plain xUnit tests, so it needs no extra package.

Requires xUnit test project (dotnet new xunit).
```csharp
using System.Globalization;
using Xunit;

public sealed record CheckoutResult(bool Succeeded, string Message);

public sealed class ShoppingCart
{
    private readonly List<decimal> _prices = new();

    public void Add(decimal price)
    {
        _prices.Add(price);
    }

    public CheckoutResult Checkout()
    {
        if (_prices.Count == 0)
        {
            return new CheckoutResult(false, "Cart is empty.");
        }

        decimal total = _prices.Sum();
        return new CheckoutResult(true, $"Total: {total.ToString(CultureInfo.InvariantCulture)}");
    }
}

public class CartCheckoutBehavior
{
    [Fact]
    public void GivenEmptyCart_WhenCheckingOut_ThenCheckoutIsRejected()
    {
        // Given
        var cart = new ShoppingCart();

        // When
        CheckoutResult result = cart.Checkout();

        // Then
        Assert.False(result.Succeeded);
        Assert.Equal("Cart is empty.", result.Message);
    }

    [Fact]
    public void GivenOneItem_WhenCheckingOut_ThenTotalIsItemPrice()
    {
        // Given
        var cart = new ShoppingCart();
        cart.Add(19.99m);

        // When
        CheckoutResult result = cart.Checkout();

        // Then
        Assert.True(result.Succeeded);
        Assert.Equal("Total: 19.99", result.Message);
    }
}
```

**Expected output**

```text
Passed!  - Failed:     0, Passed:     2, Skipped:     0, Total:     2
```

### Secure coding principles
Secure coding principles include validating input against an allowlist, failing closed when validation fails, and using the narrowest type that fits the data. This example parses a TCP port number. It accepts only digits, uses `NumberStyles.None` so signs and whitespace are rejected, and returns `null` for anything outside 1 to 65535. The method fails closed: every input that does not pass a check returns `null`.

```csharp
using System.Globalization;

static int? ParsePort(string? input)
{
    if (string.IsNullOrWhiteSpace(input))
    {
        return null;
    }

    if (!int.TryParse(input, NumberStyles.None, CultureInfo.InvariantCulture, out int port))
    {
        return null;
    }

    return port is >= 1 and <= 65535 ? port : null;
}

string[] inputs = { "8080", "0", "65536", "80x", "", "443" };

foreach (string input in inputs)
{
    int? port = ParsePort(input);
    string result = port.HasValue ? port.Value.ToString(CultureInfo.InvariantCulture) : "rejected";
    Console.WriteLine($"'{input}' -> {result}");
}
```

**Expected output**

```text
'8080' -> 8080
'0' -> rejected
'65536' -> rejected
'80x' -> rejected
'' -> rejected
'443' -> 443
```

### OWASP Top 10
The OWASP Top 10 is a list of the most critical web application security risks, maintained by the OWASP Foundation. This example stores the 2025 edition as records with one mitigation for each category. A team can use the same structure to track which category each test covers. The list and category names come from the OWASP Top 10:2025 release.

```csharp
var risks = new[]
{
    new Risk("A01:2025", "Broken Access Control", "Deny by default and check authorization on the server"),
    new Risk("A02:2025", "Security Misconfiguration", "Disable debug features and default accounts in production"),
    new Risk("A03:2025", "Software Supply Chain Failures", "Pin package versions and audit dependencies"),
    new Risk("A04:2025", "Cryptographic Failures", "Use vetted algorithms and protect keys"),
    new Risk("A05:2025", "Injection", "Use parameterized queries and encode output"),
    new Risk("A06:2025", "Insecure Design", "Model threats before writing code"),
    new Risk("A07:2025", "Authentication Failures", "Hash passwords with a slow algorithm and limit login attempts"),
    new Risk("A08:2025", "Software or Data Integrity Failures", "Verify package hashes and signed updates"),
    new Risk("A09:2025", "Security Logging and Alerting Failures", "Log security events and alert on them"),
    new Risk("A10:2025", "Mishandling of Exceptional Conditions", "Fail closed and never return stack traces to clients"),
};

Console.WriteLine($"OWASP Top 10:2025 has {risks.Length} categories.");

foreach (Risk risk in risks)
{
    Console.WriteLine($"{risk.Id} {risk.Name}: {risk.Mitigation}");
}

public sealed record Risk(string Id, string Name, string Mitigation);
```

**Expected output**

```text
OWASP Top 10:2025 has 10 categories.
A01:2025 Broken Access Control: Deny by default and check authorization on the server
A02:2025 Security Misconfiguration: Disable debug features and default accounts in production
A03:2025 Software Supply Chain Failures: Pin package versions and audit dependencies
A04:2025 Cryptographic Failures: Use vetted algorithms and protect keys
A05:2025 Injection: Use parameterized queries and encode output
A06:2025 Insecure Design: Model threats before writing code
A07:2025 Authentication Failures: Hash passwords with a slow algorithm and limit login attempts
A08:2025 Software or Data Integrity Failures: Verify package hashes and signed updates
A09:2025 Security Logging and Alerting Failures: Log security events and alert on them
A10:2025 Mishandling of Exceptional Conditions: Fail closed and never return stack traces to clients
```

### SQL injection prevention
SQL injection happens when user input changes the structure of a query. The first query below builds SQL text by string interpolation, which is unsafe, and the input `x' OR '1'='1` matches every row. The second query sends the same input as a parameter value, so the database treats it as data. The example uses `Microsoft.Data.Sqlite` with an in-memory database. The `$name` parameter syntax is SQLite syntax. The SQLite bundle is pinned to 2.1.12 because `Microsoft.Data.Sqlite` 10.0.x pulls in SQLitePCLRaw 2.1.11, which has a known high severity advisory (GHSA-2m69-gcr7-jv3q) that fails a build with `-warnaserror`.

Requires NuGet packages `Microsoft.Data.Sqlite` version 10.0.5 and `SQLitePCLRaw.bundle_e_sqlite3` version 2.1.12.
```csharp
using Microsoft.Data.Sqlite;

using var connection = new SqliteConnection("Data Source=:memory:");
connection.Open();

using (var create = connection.CreateCommand())
{
    create.CommandText = "CREATE TABLE Users (Id INTEGER PRIMARY KEY, Name TEXT NOT NULL); INSERT INTO Users (Name) VALUES ('alice'), ('bob');";
    create.ExecuteNonQuery();
}

string input = "x' OR '1'='1";

// Unsafe: the input becomes part of the SQL text.
using (var unsafeCommand = connection.CreateCommand())
{
    unsafeCommand.CommandText = $"SELECT COUNT(*) FROM Users WHERE Name = '{input}'";
    long count = (long)unsafeCommand.ExecuteScalar()!;
    Console.WriteLine($"Concatenated query matched: {count}");
}

// Safe: the input travels as a parameter value.
using (var safeCommand = connection.CreateCommand())
{
    safeCommand.CommandText = "SELECT COUNT(*) FROM Users WHERE Name = $name";
    safeCommand.Parameters.AddWithValue("$name", input);
    long count = (long)safeCommand.ExecuteScalar()!;
    Console.WriteLine($"Parameterized query matched: {count}");
}
```

**Expected output**

```text
Concatenated query matched: 2
Parameterized query matched: 0
```

### Cross-site scripting prevention
Cross-site scripting (XSS) happens when user input reaches a page as markup and the browser runs it. The fix is to encode the value for the context where it appears. `HtmlEncoder` from `System.Text.Encodings.Web` encodes text placed in an HTML body. ASP.NET Core Razor pages encode `@` output by default, so this example shows what that default does.

```csharp
using System.Text.Encodings.Web;

string comment = "<script>alert('hi')</script>";
string encoded = HtmlEncoder.Default.Encode(comment);
string html = $"<p>{encoded}</p>";

Console.WriteLine(html);
Console.WriteLine($"Contains raw script tag: {html.Contains("<script>", StringComparison.Ordinal)}");
```

**Expected output**

```text
<p>&lt;script&gt;alert(&#x27;hi&#x27;)&lt;/script&gt;</p>
Contains raw script tag: False
```

### CSRF protection
Cross-site request forgery (CSRF) tricks a logged-in browser into sending a request that the user did not intend. A defense issues an unpredictable token tied to the session and requires it on every state-changing request. This example derives the token with HMAC-SHA256 over the session ID, using a server secret that the attacker cannot read. The check uses `CryptographicOperations.FixedTimeEquals` so the comparison time does not reveal matching bytes. ASP.NET Core provides this with `AddAntiforgery` and `ValidateAntiForgeryToken`, which this example does not use.

```csharp
using System.Security.Cryptography;
using System.Text;

byte[] secret = RandomNumberGenerator.GetBytes(32);

string IssueToken(string sessionId)
{
    byte[] mac = HMACSHA256.HashData(secret, Encoding.UTF8.GetBytes(sessionId));
    return Convert.ToBase64String(mac);
}

bool ValidateToken(string sessionId, string? token)
{
    if (token is null)
    {
        return false;
    }

    byte[] actual;
    try
    {
        actual = Convert.FromBase64String(token);
    }
    catch (FormatException)
    {
        return false;
    }

    byte[] expected = HMACSHA256.HashData(secret, Encoding.UTF8.GetBytes(sessionId));
    return CryptographicOperations.FixedTimeEquals(expected, actual);
}

string token = IssueToken("session-123");

Console.WriteLine($"Request with issued token accepted: {ValidateToken("session-123", token)}");
Console.WriteLine($"Request without token accepted: {ValidateToken("session-123", null)}");
Console.WriteLine($"Token replayed in another session accepted: {ValidateToken("session-999", token)}");
```

**Expected output**

```text
Request with issued token accepted: True
Request without token accepted: False
Token replayed in another session accepted: False
```

### Authentication security
Authentication security depends on how the system stores and checks credentials. Store passwords with a slow, salted key derivation function, never with a plain hash, and compare the derived keys in constant time. This example uses PBKDF2 with HMAC-SHA256 and 600,000 iterations, which matches the OWASP guidance for that algorithm. The stored value holds the iteration count, the salt, and the derived key, so verification uses the same parameters. The `Rfc2898DeriveBytes.Pbkdf2` method exists from .NET 6.

```csharp
using System.Globalization;
using System.Security.Cryptography;

const int Iterations = 600_000;
const int SaltSize = 16;
const int KeySize = 32;

string HashPassword(string password)
{
    byte[] salt = RandomNumberGenerator.GetBytes(SaltSize);
    byte[] key = Rfc2898DeriveBytes.Pbkdf2(password, salt, Iterations, HashAlgorithmName.SHA256, KeySize);
    return $"{Iterations.ToString(CultureInfo.InvariantCulture)}.{Convert.ToBase64String(salt)}.{Convert.ToBase64String(key)}";
}

bool VerifyPassword(string password, string stored)
{
    string[] parts = stored.Split('.');
    int iterations = int.Parse(parts[0], CultureInfo.InvariantCulture);
    byte[] salt = Convert.FromBase64String(parts[1]);
    byte[] expected = Convert.FromBase64String(parts[2]);

    byte[] actual = Rfc2898DeriveBytes.Pbkdf2(password, salt, iterations, HashAlgorithmName.SHA256, expected.Length);
    return CryptographicOperations.FixedTimeEquals(actual, expected);
}

string stored = HashPassword("correct horse battery staple");

Console.WriteLine($"Iterations stored: {stored.Split('.')[0]}");
Console.WriteLine($"Correct password accepted: {VerifyPassword("correct horse battery staple", stored)}");
Console.WriteLine($"Wrong password accepted: {VerifyPassword("Tr0ub4dor&3", stored)}");
```

**Expected output**

```text
Iterations stored: 600000
Correct password accepted: True
Wrong password accepted: False
```

### Authorization policies
Authorization decides what an authenticated user may do. A policy is a named rule that reads the user's claims and the resource's properties. This example writes two rules as functions over `ClaimsPrincipal`: an admin may read any order, and a customer may read only the orders that the customer owns. In ASP.NET Core, the same rules are registered with `AddAuthorization` and `AddPolicy`.

```csharp
using System.Security.Claims;

var admin = new ClaimsPrincipal(new ClaimsIdentity(new[]
{
    new Claim(ClaimTypes.NameIdentifier, "u-1"),
    new Claim(ClaimTypes.Role, "Admin"),
}, "demo"));

var customer = new ClaimsPrincipal(new ClaimsIdentity(new[]
{
    new Claim(ClaimTypes.NameIdentifier, "u-2"),
    new Claim(ClaimTypes.Role, "Customer"),
}, "demo"));

var anonymous = new ClaimsPrincipal(new ClaimsIdentity());

// Policy: an admin can read any order. Any other user can read only their own orders.
bool CanReadOrder(ClaimsPrincipal user, string orderOwnerId)
{
    if (user.Identity?.IsAuthenticated != true)
    {
        return false;
    }

    return user.IsInRole("Admin") || user.FindFirst(ClaimTypes.NameIdentifier)?.Value == orderOwnerId;
}

Console.WriteLine($"Admin reads order of u-2: {CanReadOrder(admin, "u-2")}");
Console.WriteLine($"Customer reads own order: {CanReadOrder(customer, "u-2")}");
Console.WriteLine($"Customer reads order of u-1: {CanReadOrder(customer, "u-1")}");
Console.WriteLine($"Anonymous user reads order of u-2: {CanReadOrder(anonymous, "u-2")}");
```

**Expected output**

```text
Admin reads order of u-2: True
Customer reads own order: True
Customer reads order of u-1: False
Anonymous user reads order of u-2: False
```

### Cryptography fundamentals
Symmetric encryption uses one secret key for both encryption and decryption. AES-GCM is an authenticated encryption mode, so it detects any change to the ciphertext and throws an exception on decryption. Each encryption must use a unique nonce (a number used once) for the same key. This example encrypts a string, decrypts it, and then shows that a modified byte is rejected. The `AesGcm` constructor with a tag size exists from .NET 8.

```csharp
using System.Security.Cryptography;
using System.Text;

byte[] key = RandomNumberGenerator.GetBytes(32);
byte[] nonce = RandomNumberGenerator.GetBytes(AesGcm.NonceByteSizes.MaxSize);
byte[] plaintext = Encoding.UTF8.GetBytes("order-42 total=19.99");
byte[] ciphertext = new byte[plaintext.Length];
byte[] tag = new byte[AesGcm.TagByteSizes.MaxSize];

using (var aes = new AesGcm(key, tag.Length))
{
    aes.Encrypt(nonce, plaintext, ciphertext, tag);

    byte[] decrypted = new byte[ciphertext.Length];
    aes.Decrypt(nonce, ciphertext, tag, decrypted);
    Console.WriteLine($"Decrypted: {Encoding.UTF8.GetString(decrypted)}");
}

// Flip one bit of the ciphertext. Decryption must fail.
ciphertext[0] ^= 0xFF;

try
{
    using var aes = new AesGcm(key, tag.Length);
    aes.Decrypt(nonce, ciphertext, tag, new byte[ciphertext.Length]);
    Console.WriteLine("Tampered data accepted");
}
catch (CryptographicException)
{
    Console.WriteLine("Tampered data rejected");
}
```

**Expected output**

```text
Decrypted: order-42 total=19.99
Tampered data rejected
```

### Encryption and hashing
Encryption is reversible with the right key. A hash is a one-way function that maps input to a fixed-size digest, so the same input always gives the same digest. SHA-256 computes a plain digest, and HMAC-SHA256 adds a secret key so that only holders of the key can produce a valid tag. This example prints the SHA-256 digest of `abc` and an HMAC tag with a known test vector. The `Convert.ToHexStringLower` method requires .NET 9 or later.

```csharp
using System.Security.Cryptography;
using System.Text;

byte[] message = Encoding.UTF8.GetBytes("abc");
string sha256 = Convert.ToHexStringLower(SHA256.HashData(message));
Console.WriteLine($"SHA-256(\"abc\") = {sha256}");
Console.WriteLine($"Digest length in bytes: {SHA256.HashData(message).Length}");

byte[] key = Encoding.UTF8.GetBytes("key");
byte[] data = Encoding.UTF8.GetBytes("The quick brown fox jumps over the lazy dog");
string tag = Convert.ToHexStringLower(HMACSHA256.HashData(key, data));
Console.WriteLine($"HMAC-SHA256 = {tag}");
```

**Expected output**

```text
SHA-256("abc") = ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad
Digest length in bytes: 32
HMAC-SHA256 = f7bc83f430538424b13298e6aa6fb143ef4d59a14946175997479dbc2d1a3cd8
```

### Secrets management
Secrets such as database passwords and API keys must come from the environment or a secret store, never from source code or a committed configuration file. This example reads a required secret from an environment variable and fails with a clear message when it is missing. The example sets the variable inside the process to simulate a deployment platform that injects the value at start-up. In ASP.NET Core development, user secrets and Azure Key Vault (covered in topic 18) play the same role.

```csharp
static string RequireSecret(string name)
{
    string? value = Environment.GetEnvironmentVariable(name);
    if (string.IsNullOrEmpty(value))
    {
        throw new InvalidOperationException($"Required secret '{name}' is not set.");
    }

    return value;
}

try
{
    RequireSecret("CSHARP_MASTERY_DEMO_SECRET");
}
catch (InvalidOperationException ex)
{
    Console.WriteLine(ex.Message);
}

// Simulates the platform injecting the value for this process only.
Environment.SetEnvironmentVariable("CSHARP_MASTERY_DEMO_SECRET", "value-from-platform");
Console.WriteLine($"Loaded secret with length {RequireSecret("CSHARP_MASTERY_DEMO_SECRET").Length}");
```

**Expected output**

```text
Required secret 'CSHARP_MASTERY_DEMO_SECRET' is not set.
Loaded secret with length 19
```

### Certificate management
A certificate binds a public key to an identity, and it expires. Certificate management means tracking the expiry date, keeping the private key protected, and renewing before the certificate lapses. This example creates a 30-day self-signed certificate for test use, then checks whether it has expired and whether it falls within a 45-day renewal window. The `CertificateRequest` class exists from .NET Core 3.0.

```csharp
using System.Security.Cryptography;
using System.Security.Cryptography.X509Certificates;

using X509Certificate2 certificate = CreateSelfSigned("orders.local", 30);

Console.WriteLine($"Subject: {certificate.Subject}");
Console.WriteLine($"Has private key: {certificate.HasPrivateKey}");
Console.WriteLine($"Expired: {DateTimeOffset.UtcNow > certificate.NotAfter}");
Console.WriteLine($"Renew within 45 days: {certificate.NotAfter < DateTimeOffset.UtcNow.AddDays(45)}");

static X509Certificate2 CreateSelfSigned(string name, int validDays)
{
    RSA rsa = RSA.Create(2048);
    var request = new CertificateRequest($"CN={name}", rsa, HashAlgorithmName.SHA256, RSASignaturePadding.Pkcs1);
    return request.CreateSelfSigned(DateTimeOffset.UtcNow.AddDays(-1), DateTimeOffset.UtcNow.AddDays(validDays));
}
```

**Expected output**

```text
Subject: CN=orders.local
Has private key: True
Expired: False
Renew within 45 days: True
```

### Secure API design
Secure API design rejects unknown fields, validates every field, and never lets the client set fields that the server owns. Overposting happens when a client sends a field such as `role` and the server binds it to the model. This example deserializes a request into a DTO that has no `Role` property, so the extra field is ignored, and it validates the DTO with data annotations. The error output names the invalid member and does not print internal details. The `Validator` class and `ValidationContext` type come from `System.ComponentModel.DataAnnotations`.

```csharp
using System.ComponentModel.DataAnnotations;
using System.Text.Json;

string invalidJson = """{"name":"Ada","email":"not-an-email","role":"Admin"}""";
CreateUserRequest invalid = JsonSerializer.Deserialize<CreateUserRequest>(invalidJson, new JsonSerializerOptions(JsonSerializerDefaults.Web))!;

var errors = new List<ValidationResult>();
bool valid = Validator.TryValidateObject(invalid, new ValidationContext(invalid), errors, validateAllProperties: true);

Console.WriteLine($"Valid: {valid}");
Console.WriteLine($"Invalid members: {string.Join(", ", errors.SelectMany(e => e.MemberNames))}");

string validJson = """{"name":"Ada","email":"ada@example.com","role":"Admin"}""";
CreateUserRequest request = JsonSerializer.Deserialize<CreateUserRequest>(validJson, new JsonSerializerOptions(JsonSerializerDefaults.Web))!;

// The server assigns the role. The client's role value was never bound.
var user = new User(request.Name, request.Email, "Customer");
Console.WriteLine($"Created {user.Name} with role {user.Role}");

public sealed class CreateUserRequest
{
    [Required]
    [StringLength(50, MinimumLength = 2)]
    public string Name { get; init; } = "";

    [Required]
    [EmailAddress]
    public string Email { get; init; } = "";
}

public sealed record User(string Name, string Email, string Role);
```

**Expected output**

```text
Valid: False
Invalid members: Email
Created Ada with role Customer
```

### Threat modeling
Threat modeling lists what can go wrong in a design before the code is written. The STRIDE method sorts threats into six categories: spoofing, tampering, repudiation, information disclosure, denial of service, and elevation of privilege. For each threat, record the component, the scenario, and the mitigation. This example stores a small threat model as records and prints it, so the list can be reviewed and kept under version control.

```csharp
Threat[] threats =
{
    new("Login endpoint", "Spoofing", "Stolen password used to impersonate a customer", "Rate limit logins and require MFA for admins"),
    new("Order database", "Tampering", "Order totals edited directly in the database", "Restrict write access to the service account and audit changes"),
    new("Audit log", "Repudiation", "Customer denies placing an order", "Write append-only audit events that include the user ID"),
    new("Order API", "Information disclosure", "Another customer's order is returned", "Check ownership on every read"),
    new("Order API", "Denial of service", "Large request bodies exhaust memory", "Set a maximum request body size"),
    new("Role assignment", "Elevation of privilege", "A customer role is changed to Admin", "Assign roles only through the identity provider"),
};

Console.WriteLine($"Threats recorded: {threats.Length}");

for (int i = 0; i < threats.Length; i++)
{
    Threat threat = threats[i];
    Console.WriteLine($"{i + 1}. [{threat.Category}] {threat.Component}: {threat.Scenario}. Mitigation: {threat.Mitigation}.");
}

public sealed record Threat(string Component, string Category, string Scenario, string Mitigation);
```

**Expected output**

```text
Threats recorded: 6
1. [Spoofing] Login endpoint: Stolen password used to impersonate a customer. Mitigation: Rate limit logins and require MFA for admins.
2. [Tampering] Order database: Order totals edited directly in the database. Mitigation: Restrict write access to the service account and audit changes.
3. [Repudiation] Audit log: Customer denies placing an order. Mitigation: Write append-only audit events that include the user ID.
4. [Information disclosure] Order API: Another customer's order is returned. Mitigation: Check ownership on every read.
5. [Denial of service] Order API: Large request bodies exhaust memory. Mitigation: Set a maximum request body size.
6. [Elevation of privilege] Role assignment: A customer role is changed to Admin. Mitigation: Assign roles only through the identity provider.
```

### Supply-chain security
Supply-chain security checks that the packages you run are the packages you reviewed. A pinned hash records the SHA-256 digest of an artifact when you approve it, and the build rejects any artifact whose digest differs. NuGet lock files and `dotnet list package --vulnerable --include-transitive` cover the restore and audit steps. This example simulates a downloaded package with a temporary file, checks it against a pinned digest, then changes one byte and checks again.

```csharp
using System.Security.Cryptography;
using System.Text;

const string PinnedSha256 = "2e547448dcd0f2fcd9dbc386d33f1553369883451898177559bcf3e3b1083d16";

static string HashOf(string file) => Convert.ToHexStringLower(SHA256.HashData(File.ReadAllBytes(file)));

string path = Path.Combine(Path.GetTempPath(), "csharp-mastery-demo.nupkg");

try
{
    // Stands in for a downloaded package.
    File.WriteAllBytes(path, Encoding.UTF8.GetBytes("package bytes"));
    Console.WriteLine($"Pinned hash matches: {HashOf(path) == PinnedSha256}");

    File.WriteAllBytes(path, Encoding.UTF8.GetBytes("package bytes, modified"));
    Console.WriteLine($"Pinned hash matches after change: {HashOf(path) == PinnedSha256}");
}
finally
{
    File.Delete(path);
}
```

**Expected output**

```text
Pinned hash matches: True
Pinned hash matches after change: False
```

## Common pitfalls
- Testing private details instead of behavior. A test that reads private fields breaks on every refactor even when the output stays the same. Assert on the public result of the method.
- Sharing mutable state between tests. A test passes alone and fails after another test runs. Create fresh objects inside each test, because xUnit creates a new test class instance for each test method.
- Mocking a type you do not own. A mock of a third-party client passes, but the real client throws in production. Wrap the third-party type in your own interface and cover the wrapper with an integration test.
- Using `Thread.Sleep` to wait for asynchronous work. The test is slow and flaky on a busy CI machine. Await the `Task` or wait for an event that signals completion.
- Reading the system clock or an unseeded random generator inside the code under test. The test result changes from run to run. Inject a clock interface and use a fixed random seed.
- Treating a passing load test as proof of capacity. A test with small data and a warm cache predicts little about production. Run the test with production-like data volume and compare the result with a stated target.
- Building SQL with string interpolation. An input such as `x' OR '1'='1` returns every row. Pass each value as a parameter.
- Comparing secrets, hashes, or tokens with `==`. The comparison stops at the first differing byte, which leaks timing information. Use `CryptographicOperations.FixedTimeEquals`.
- Storing passwords with a single SHA-256 hash. A fast hash lets an attacker test billions of guesses per second. Use PBKDF2, bcrypt, scrypt, or Argon2 with a unique salt per password.
- Binding client-supplied fields such as `role` to a domain model. A client can grant itself privileges. Bind only to a request DTO that lacks server-owned fields, and set those fields on the server.
- Committing secrets to source control. The secret stays in the Git history even after you delete the line. Rotate the secret, then read it from user secrets, environment variables, or a secret store.
- Writing your own encryption algorithm. A custom design usually has flaws that a vetted library avoids. Use `AesGcm` or another algorithm from the .NET cryptography classes.
- Ignoring transitive dependencies. A vulnerable package that your direct dependency pulls in stays in the build. Run `dotnet list package --vulnerable --include-transitive` in CI and fail the build on a finding.

## Mastery challenge
Build a secure API with comprehensive automated security and integration tests.
