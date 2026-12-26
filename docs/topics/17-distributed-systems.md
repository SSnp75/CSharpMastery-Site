# Distributed Systems

## Concept

A distributed system runs its work on several processes connected by a network. Each process has its own memory and can fail on its own. A call to another process can succeed, fail, or time out, and the caller often cannot tell which of these happened. Most design choices in this topic follow from that uncertainty.

A monolith deploys all of its features as one process. A microservice owns one business capability, keeps its own data, and talks to other services over the network. A service-oriented architecture (SOA) shares contracts between services, often through a central integration layer. Microservices reduce coupling between teams, but they add network latency, contract versioning work, and operational cost.

Services exchange data in two ways. Synchronous calls, such as REST and gRPC, wait for a reply. Asynchronous messages travel through a message broker such as RabbitMQ or Kafka, so the sender does not wait for the receiver. Asynchronous messaging leads to eventual consistency: services agree after a delay instead of at the moment of each write.

The patterns in this topic handle the failures that follow from these choices. Idempotency makes retries safe. Retry policies, circuit breakers, and bulkheads limit how far a failure spreads. The saga pattern and the outbox pattern keep business changes consistent across services without one shared database transaction. Distributed tracing shows where a request spends its time. The CAP theorem describes the choice a system makes during a network partition, and horizontal scaling adds nodes to handle more load.

## Syntax

```text
<message-type> {
    MessageId: <unique-identifier>
    CorrelationId: <identifier-shared-by-related-messages>
    Payload: <serialized-body>
}
```

This grammar describes the envelope that a message broker delivers. The `MessageId` identifies one message, and a consumer can use it to detect duplicates. The `CorrelationId` links the messages of one business operation, such as an order and its payment. The `Payload` carries the data in an agreed format such as JSON or Protocol Buffers. Field names such as `MessageId` are conventions chosen by each team, not rules of the C# language.

## Use cases

### Monolith vs. microservices

A monolith calls its payment code as an ordinary method in the same process, so the call cannot fail because of the network. A microservice makes the same call across a network, so it must handle timeouts. This example models both calls in one program.

```csharp
// Monolith: the checkout calls payment code in the same process.
bool InProcessCharge(decimal amount) => amount > 0;

// Microservice: the same call crosses the network and can time out.
bool RemoteCharge(decimal amount) =>
    throw new TimeoutException("payments service did not respond within 2 seconds");

decimal orderTotal = 42.50m;
Console.WriteLine($"Monolith charge: {InProcessCharge(orderTotal)}");

try
{
    Console.WriteLine($"Microservice charge: {RemoteCharge(orderTotal)}");
}
catch (TimeoutException ex)
{
    Console.WriteLine($"Microservice failed: {ex.Message}");
}
```

**Expected output**

```text
Monolith charge: True
Microservice failed: payments service did not respond within 2 seconds
```

### Service-oriented architecture

Services in an SOA agree on shared contracts, such as request and reply types, and they do not share internal classes. The example uses two records as the contract between a caller and an inventory service. Records need C# 9 (.NET 5) or later.

```csharp
using System.Collections.Generic;

// The inventory service owns its data. Callers see only the contract types below.
var inventory = new Dictionary<string, int> { ["BOOK-1"] = 5 };

StockReply ReserveStock(StockRequest request)
{
    var remaining = inventory[request.Sku] - request.Quantity;
    var reserved = remaining >= 0;
    if (reserved)
    {
        inventory[request.Sku] = remaining;
    }

    return new StockReply(request.Sku, reserved, inventory[request.Sku]);
}

var reply = ReserveStock(new StockRequest("BOOK-1", 2));
Console.WriteLine($"{reply.Sku}: reserved={reply.Reserved}, remaining={reply.Remaining}");

public record StockRequest(string Sku, int Quantity);
public record StockReply(string Sku, bool Reserved, int Remaining);
```

**Expected output**

```text
BOOK-1: reserved=True, remaining=3
```

### REST

REST exposes resources through HTTP methods and URLs. A client sends `POST /orders` with a JSON body and the header `Content-Type: application/json`. The example serializes the request body with `System.Text.Json`, which ships with .NET, and reads it back.

```csharp
using System.Text.Json;

var order = new OrderRequest("ORD-100", new[] { "BOOK-1" }, 2);
string json = JsonSerializer.Serialize(order);
Console.WriteLine(json);

var parsed = JsonSerializer.Deserialize<OrderRequest>(json);
Console.WriteLine($"{parsed!.OrderId} has {parsed.Items.Length} item type(s)");

public record OrderRequest(string OrderId, string[] Items, int Quantity);
```

**Expected output**

```text
{"OrderId":"ORD-100","Items":["BOOK-1"],"Quantity":2}
ORD-100 has 1 item type(s)
```

### gRPC

gRPC defines its messages in a `.proto` file, generates client and server code from that file, and sends the messages as binary Protocol Buffers over HTTP/2. This example encodes one field with the Protocol Buffers rules. Field 1 with a varint value starts with the tag byte `(1 << 3) | 0`, which is `0x08`. The value follows in base-128 groups, with the high bit set on every group except the last. The example needs C# 7 or later and no package.

```csharp
// Encodes field 1 of a message as a varint, following the Protocol Buffers wire format.
static byte[] EncodeField1(uint value)
{
    var bytes = new List<byte> { 0x08 };
    while (value >= 0x80)
    {
        bytes.Add((byte)((value & 0x7F) | 0x80));
        value >>= 7;
    }

    bytes.Add((byte)value);
    return bytes.ToArray();
}

Console.WriteLine(BitConverter.ToString(EncodeField1(150)));
```

**Expected output**

```text
08-96-01
```

### RabbitMQ

RabbitMQ places messages in queues. A consumer acknowledges each message after it finishes the work. If the consumer disconnects before the acknowledgment, the broker delivers the message again. This example uses an in-memory queue to show that redelivery. It does not connect to RabbitMQ.

```csharp
// In-memory stand-in for a RabbitMQ queue. A message leaves the queue only after an acknowledgment.
var queue = new Queue<string>(new[] { "order-1", "order-2" });

var received = queue.Dequeue();
Console.WriteLine($"consumer 1 received {received} and crashed before the ack");
queue.Enqueue(received); // the broker redelivers the unacknowledged message

while (queue.Count > 0)
{
    var message = queue.Dequeue();
    Console.WriteLine($"consumer 2 processed {message} and sent the ack");
}
```

**Expected output**

```text
consumer 1 received order-1 and crashed before the ack
consumer 2 processed order-2 and sent the ack
consumer 2 processed order-1 and sent the ack
```

### Kafka

Kafka stores each topic as one or more partitions. A partition is an append-only log, and each record gets an offset, its position in that log. Records with the same key go to the same partition, so their order holds. The example uses a simple character-sum hash to choose a partition. Kafka's client uses a murmur2 hash instead, but the principle is the same.

```csharp
// A topic with three partitions. Each partition is an append-only log.
var partitions = Enumerable.Range(0, 3).Select(_ => new List<string>()).ToArray();

void Produce(string key, string value)
{
    // The same key always maps to the same partition, so the events of one customer stay in order.
    int partition = key.Sum(c => (int)c) % partitions.Length;
    partitions[partition].Add(value);
    Console.WriteLine($"{key} -> partition {partition}, offset {partitions[partition].Count - 1}");
}

Produce("customer-7", "created");
Produce("customer-7", "paid");
Produce("customer-9", "created");
```

**Expected output**

```text
customer-7 -> partition 1, offset 0
customer-7 -> partition 1, offset 1
customer-9 -> partition 0, offset 0
```

### Event-driven architecture

In an event-driven design, a service publishes an event when something happens, and any number of other services react to it. The publisher does not know which services listen. The example uses a list of handlers as a stand-in for a broker topic. The `OrderPlaced` record needs C# 9 (.NET 5) or later.

```csharp
using System.Globalization;

var handlers = new List<Action<OrderPlaced>>
{
    e => Console.WriteLine($"billing: charge {e.Total.ToString(CultureInfo.InvariantCulture)} for {e.OrderId}"),
    e => Console.WriteLine($"shipping: prepare {e.OrderId}")
};

void Publish(OrderPlaced evt)
{
    foreach (var handler in handlers)
    {
        handler(evt);
    }
}

Publish(new OrderPlaced("ORD-200", 59.90m));

public record OrderPlaced(string OrderId, decimal Total);
```

**Expected output**

```text
billing: charge 59.90 for ORD-200
shipping: prepare ORD-200
```

### Eventual consistency

A write to the primary replica takes effect at once. Other replicas receive the change later, so a read from a replica can return an older value for a short time. This example models a primary store, a replica, and a queue of pending updates.

```csharp
using System.Collections.Generic;

var primary = new Dictionary<string, int> { ["BOOK-1"] = 5 };
var replica = new Dictionary<string, int>(primary);
var pending = new Queue<(string Sku, int Count)>();

primary["BOOK-1"] = 3;
pending.Enqueue(("BOOK-1", 3));
Console.WriteLine($"primary: {primary["BOOK-1"]}, replica before sync: {replica["BOOK-1"]}");

while (pending.Count > 0)
{
    var (sku, count) = pending.Dequeue();
    replica[sku] = count;
}

Console.WriteLine($"replica after sync: {replica["BOOK-1"]}");
```

**Expected output**

```text
primary: 3, replica before sync: 5
replica after sync: 3
```

### Distributed transactions

A distributed transaction spans two or more databases or services and must commit or roll back as one unit. Two-phase commit (2PC) does this in two rounds. In the prepare round, a coordinator asks each participant whether it can commit. In the commit round, the coordinator commits only if every participant voted yes. Otherwise it rolls back everywhere. The example models the vote and the decision.

```csharp
var participants = new[]
{
    (Name: "Orders", Votes: true),
    (Name: "Payments", Votes: true),
    (Name: "Inventory", Votes: false)
};

foreach (var participant in participants)
{
    Console.WriteLine($"{participant.Name} prepare: {(participant.Votes ? "yes" : "no")}");
}

var allVotedYes = participants.All(p => p.Votes);
Console.WriteLine(allVotedYes ? "coordinator: commit all" : "coordinator: roll back all");
```

**Expected output**

```text
Orders prepare: yes
Payments prepare: yes
Inventory prepare: no
coordinator: roll back all
```

### Saga pattern

A saga splits a business process into local steps. Each step has a compensating action that undoes its effect. When a step fails, the saga runs the compensations for the completed steps in reverse order. The example charges a payment, fails to reserve stock, and then refunds the payment.

```csharp
var compensations = new Stack<(string Name, Action Undo)>();

bool RunStep(string name, bool succeeds, Action undo)
{
    if (!succeeds)
    {
        Console.WriteLine($"{name} failed");
        return false;
    }

    Console.WriteLine($"{name} done");
    compensations.Push((name, undo));
    return true;
}

bool completed = RunStep("charge payment", true, () => Console.WriteLine("refund payment"))
    && RunStep("reserve stock", false, () => Console.WriteLine("release stock"))
    && RunStep("create shipment", true, () => Console.WriteLine("cancel shipment"));

if (!completed)
{
    while (compensations.Count > 0)
    {
        var step = compensations.Pop();
        Console.Write($"compensate {step.Name}: ");
        step.Undo();
    }
}
```

**Expected output**

```text
charge payment done
reserve stock failed
compensate charge payment: refund payment
```

### Outbox pattern

The outbox pattern writes the business change and an outbox message in one local database transaction. A separate relay process reads the unsent messages from the outbox and publishes them to the broker. If the broker is down, the message stays in the outbox until the relay succeeds. The example models the outbox with a list, and it uses a record for each message. The `with` expression needs C# 9 (.NET 5) or later.

```csharp
var orders = new List<string>();
var outbox = new List<OutboxMessage>();

void PlaceOrder(string orderId)
{
    // In a real system, both writes belong to one database transaction.
    orders.Add(orderId);
    outbox.Add(new OutboxMessage(outbox.Count + 1, $"OrderPlaced:{orderId}", false));
}

PlaceOrder("ORD-300");
Console.WriteLine($"orders={orders.Count}, outbox pending={outbox.Count(m => !m.Published)}");

// The relay publishes each pending message and marks it as sent.
for (int i = 0; i < outbox.Count; i++)
{
    if (!outbox[i].Published)
    {
        Console.WriteLine($"published {outbox[i].Payload}");
        outbox[i] = outbox[i] with { Published = true };
    }
}

public record OutboxMessage(int Id, string Payload, bool Published);
```

**Expected output**

```text
orders=1, outbox pending=1
published OrderPlaced:ORD-300
```

### Idempotency

An idempotent operation gives the same result when it runs more than once with the same input. Retries depend on this property. The example stores each idempotency key in a `HashSet<string>`, so a retried charge is ignored. A production system stores the keys in the same database transaction as the charge.

```csharp
using System.Globalization;

var processed = new HashSet<string>();
decimal balance = 100m;

void Charge(string idempotencyKey, decimal amount)
{
    if (!processed.Add(idempotencyKey))
    {
        Console.WriteLine($"{idempotencyKey}: duplicate ignored");
        return;
    }

    balance -= amount;
    Console.WriteLine($"{idempotencyKey}: charged {amount.ToString(CultureInfo.InvariantCulture)}");
}

Charge("pay-ORD-1", 25m);
Charge("pay-ORD-1", 25m); // the client retries after a timeout
Console.WriteLine($"balance={balance.ToString(CultureInfo.InvariantCulture)}");
```

**Expected output**

```text
pay-ORD-1: charged 25
pay-ORD-1: duplicate ignored
balance=75
```

### Retry policies

A retry policy repeats a failed call a limited number of times and waits longer between attempts. Exponential backoff doubles the wait after each failure. Production code adds jitter, a random offset, so that many clients do not retry at the same moment. Libraries such as Polly, through the `Microsoft.Extensions.Http.Resilience` package, implement these policies. This example prints each wait instead of sleeping, so the output is fixed.

```csharp
int attempt = 0;
const int maxAttempts = 4;
var delayMs = 100;

bool Call()
{
    attempt++;
    return attempt == 3; // the service succeeds on the third attempt
}

while (true)
{
    if (Call())
    {
        Console.WriteLine($"succeeded on attempt {attempt}");
        break;
    }

    if (attempt >= maxAttempts)
    {
        Console.WriteLine("gave up");
        break;
    }

    Console.WriteLine($"attempt {attempt} failed, waiting {delayMs} ms");
    delayMs *= 2;
}
```

**Expected output**

```text
attempt 1 failed, waiting 100 ms
attempt 2 failed, waiting 200 ms
succeeded on attempt 3
```

### Circuit breakers

A circuit breaker stops calls to a failing dependency. After a set number of consecutive failures, the breaker opens and rejects calls at once. The dependency then gets time to recover. A full implementation also has a half-open state that lets one trial call through after a timeout. This example shows the closed and open states.

```csharp
const int failureThreshold = 3;
int failures = 0;
string state = "Closed";

bool Call(bool serviceUp)
{
    if (state == "Open")
    {
        Console.WriteLine("rejected: circuit open");
        return false;
    }

    if (serviceUp)
    {
        failures = 0;
        return true;
    }

    failures++;
    if (failures >= failureThreshold)
    {
        state = "Open";
    }

    Console.WriteLine($"failure {failures}, state {state}");
    return false;
}

for (int i = 0; i < 5; i++)
{
    Call(serviceUp: false);
}
```

**Expected output**

```text
failure 1, state Closed
failure 2, state Closed
failure 3, state Open
rejected: circuit open
rejected: circuit open
```

### Bulkheads

A bulkhead isolates resources for each dependency, so that one slow dependency cannot use up every thread or connection. The example gives payments two concurrent slots and inventory five. The third payment call is rejected at once, and inventory still accepts calls. `SemaphoreSlim.Wait(0)` returns `false` at once when no slot is free.

```csharp
var paymentSlots = new SemaphoreSlim(2);
var inventorySlots = new SemaphoreSlim(5);

for (int i = 1; i <= 3; i++)
{
    var result = paymentSlots.Wait(0) ? "accepted" : "rejected, bulkhead full";
    Console.WriteLine($"payment call {i}: {result}");
}

var inventoryResult = inventorySlots.Wait(0) ? "accepted" : "rejected";
Console.WriteLine($"inventory call: {inventoryResult}");
```

**Expected output**

```text
payment call 1: accepted
payment call 2: accepted
payment call 3: rejected, bulkhead full
inventory call: accepted
```

### Service discovery

Service discovery maps a service name to the network addresses of its running instances. Clients ask the registry for an address instead of using a fixed address. This example uses a round-robin choice over two instances. The addresses are fixed sample values for the model.

```csharp
var registry = new Dictionary<string, List<string>>
{
    ["inventory"] = new() { "10.0.0.11:8080", "10.0.0.12:8080" }
};

int next = 0;

string Resolve(string service)
{
    var instances = registry[service];
    var address = instances[next % instances.Count];
    next++;
    return address;
}

for (int i = 0; i < 3; i++)
{
    Console.WriteLine($"inventory -> {Resolve("inventory")}");
}
```

**Expected output**

```text
inventory -> 10.0.0.11:8080
inventory -> 10.0.0.12:8080
inventory -> 10.0.0.11:8080
```

### Distributed caching (Redis)

A distributed cache, such as Redis, holds values that several service instances share. The cache-aside pattern reads the cache first. On a miss, the code loads the value from the database, stores it with a time to live (TTL), and returns it. The example uses a simulated clock in seconds, so the TTL behavior is fixed. A real application uses `IDistributedCache` or the StackExchange.Redis client.

```csharp
var cache = new Dictionary<string, (string Value, long ExpiresAt)>();
long now = 0; // simulated time in seconds

string LoadFromDatabase(string key)
{
    Console.WriteLine($"db read {key}");
    return "Widget";
}

string Get(string key, long ttlSeconds)
{
    if (cache.TryGetValue(key, out var entry) && entry.ExpiresAt > now)
    {
        Console.WriteLine("cache hit");
        return entry.Value;
    }

    Console.WriteLine("cache miss");
    var value = LoadFromDatabase(key);
    cache[key] = (value, now + ttlSeconds);
    return value;
}

Get("product:1", 60);
now = 30;
Get("product:1", 60);
now = 61;
Get("product:1", 60);
```

**Expected output**

```text
cache miss
db read product:1
cache hit
cache miss
db read product:1
```

### Distributed tracing

Distributed tracing gives each request a trace ID that every service carries forward. Each unit of work is a span, and a child span records its parent. The trace ID lets a tracing backend join the spans from every service into one view. In .NET, `ActivitySource` and `Activity` create spans, and OpenTelemetry exports them. The example uses an `ActivityListener` so the spans are created without an exporter.

```csharp
using System.Diagnostics;

var source = new ActivitySource("Shop.Orders");
using var listener = new ActivityListener
{
    ShouldListenTo = s => s.Name == "Shop.Orders",
    Sample = (ref ActivityCreationOptions<ActivityContext> options) => ActivitySamplingResult.AllData
};
ActivitySource.AddActivityListener(listener);

using (var root = source.StartActivity("PlaceOrder"))
using (var child = source.StartActivity("ChargePayment"))
{
    Console.WriteLine($"{child!.OperationName} parent={child.Parent?.OperationName}");
    Console.WriteLine($"same trace: {child.TraceId == root!.TraceId}");
}
```

**Expected output**

```text
ChargePayment parent=PlaceOrder
same trace: True
```

### Fault tolerance

Fault tolerance keeps a service useful when a dependency fails. A common technique is a fallback: the service returns the last known good value when the remote call fails. The example stores each successful price and serves the stored value after a timeout.

```csharp
var lastKnownPrices = new Dictionary<string, string> { ["BOOK-1"] = "12.00" };

string FetchPrice(string sku) => throw new TimeoutException("pricing service timed out");

string GetPrice(string sku)
{
    try
    {
        var price = FetchPrice(sku);
        lastKnownPrices[sku] = price;
        return price;
    }
    catch (TimeoutException)
    {
        Console.WriteLine($"{sku}: remote call failed, serving last known price");
        return lastKnownPrices[sku];
    }
}

Console.WriteLine($"price={GetPrice("BOOK-1")}");
```

**Expected output**

```text
BOOK-1: remote call failed, serving last known price
price=12.00
```

### CAP theorem

The CAP theorem says that during a network partition, a distributed data store must choose between consistency (C) and availability (A). A CP system rejects writes that it cannot confirm with a quorum. An AP system accepts the write locally and reconciles the replicas after the partition heals. The example models a three-node cluster where only one node is reachable.

```csharp
int totalNodes = 3;
int reachableNodes = 1; // the partition isolates two of the three nodes
int quorum = totalNodes / 2 + 1;

Console.WriteLine($"quorum needed: {quorum}, reachable: {reachableNodes}");
Console.WriteLine($"CP choice: {(reachableNodes >= quorum ? "write accepted" : "write rejected to keep consistency")}");
Console.WriteLine($"AP choice: write accepted on {reachableNodes} node, replicas diverge until healed");
```

**Expected output**

```text
quorum needed: 2, reachable: 1
CP choice: write rejected to keep consistency
AP choice: write accepted on 1 node, replicas diverge until healed
```

### Horizontal scaling

Horizontal scaling adds nodes instead of making one node larger. A simple modulo rule assigns each key to a node, but changing the node count moves most keys. Consistent hashing reduces that movement. The example uses FNV-1a, a hash whose result does not change between processes, unlike `string.GetHashCode`. It counts how many keys move when the cluster grows from three nodes to four.

```csharp
// FNV-1a hash: the same input gives the same output in every process.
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

string[] carts = { "cart-1", "cart-2", "cart-3", "cart-4", "cart-5", "cart-6" };

var before = carts.ToDictionary(cart => cart, cart => Fnv1a(cart) % 3);
var after = carts.ToDictionary(cart => cart, cart => Fnv1a(cart) % 4);

int moved = carts.Count(cart => before[cart] != after[cart]);
Console.WriteLine($"carts that move from 3 to 4 nodes: {moved} of {carts.Length}");
```

**Expected output**

```text
carts that move from 3 to 4 nodes: 5 of 6
```

## Common pitfalls

- Treating a remote call like a local method call. The caller assumes the call succeeded and skips error handling. The symptom is an order that is marked paid while the payment service never answered. The fix is to handle timeouts and to design each call for partial failure.
- Retrying a non-idempotent operation. A timed-out charge runs twice, and the customer pays twice. The fix is an idempotency key that the receiver checks before it applies the change.
- Using `string.GetHashCode` to pick a node or partition. Its value changes between processes in .NET, so two instances route the same key to different nodes. The fix is a stable hash such as FNV-1a or murmur2.
- Retrying with no delay and no limit. Every client retries at once, and the struggling service receives more load. The fix is exponential backoff with jitter and a maximum attempt count.
- Publishing an event before the database commit. A consumer reacts to an order that was never saved. The symptom is a shipment for a missing order. The fix is the outbox pattern, which writes the event in the same transaction as the change.
- Assuming a message arrives once and in order. A broker can redeliver a message or deliver messages out of order across partitions. The symptom is a duplicate or reversed update. The fix is an idempotent consumer that orders events by a version number.
- Sharing one database between services. Services couple through the schema, and a change in one service breaks the others. The fix is to give each service its own data store and to exchange data through contracts or events.
- Using a circuit breaker with no fallback. Calls fail fast, but the user still sees an error. The fix is a fallback response, such as a cached value, for the calls that the breaker rejects.

## Mastery challenge

Build an event-driven order-processing system using multiple .NET services.
