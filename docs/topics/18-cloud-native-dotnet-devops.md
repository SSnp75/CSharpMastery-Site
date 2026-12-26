# Cloud-Native .NET and DevOps

## Concept

Cloud-native .NET means building services that run in containers, report their health, emit telemetry, and reach production through automated pipelines. A container packages an app with its runtime and dependencies, so the same image runs on a laptop, in CI, and in a cluster. Kubernetes schedules those containers, restarts failed ones, and routes traffic to healthy ones. Helm packages the Kubernetes manifests of an application into a chart that you can install and upgrade with one command.

If you know Python tooling, the mapping is direct. A Dockerfile plays the role of a requirements file plus a run script. `dotnet test` in a pipeline plays the role of `pytest`, and `dotnet restore` resolves packages the way `pip install` does. The difference is the build output. .NET compiles to assemblies, and a multi-stage Docker build copies only those assemblies into the final image, so the SDK never ships to production.

Azure hosts the same containers and code without you managing servers. App Service, Functions, Container Apps, and Azure Kubernetes Service (AKS) offer increasing amounts of control. Azure Service Bus carries messages between services, and Azure Key Vault stores secrets. Infrastructure as Code tools such as Terraform describe these resources in files that a pipeline reviews and applies.

Delivery also depends on observability and safe rollout. OpenTelemetry produces traces, metrics, and logs. Prometheus stores metrics, and Grafana charts them and evaluates alert rules. Health checks tell an orchestrator whether an instance can receive traffic. Blue-green and canary deployments limit the number of users a bad release can reach, and a rollback path returns the system to the last known good version.

## Syntax

```text
FROM <base-image> [AS <stage-name>]
RUN <command>
COPY [--from=<stage-name>] <source> <destination>
ENTRYPOINT ["<executable>", "<argument>"]
```

This grammar shows the Dockerfile instructions that the Docker build use cases use. Docker reads a Dockerfile from top to bottom, and each instruction creates a cached layer. `FROM` starts a build stage, and `AS` names the stage so that a later stage can copy from it with `COPY --from`. `ENTRYPOINT` sets the process that the container runs. Docker accepts lowercase instruction names, but uppercase is the convention.

## Use cases

### Docker

A Dockerfile describes an image, and `docker run` starts a container from that image. The C# program below prints a greeting and the .NET major version, so you can see which runtime the container uses. The example targets .NET 10 (`net10.0`). `Environment.Version.Major` prints only the major version, so the output does not change with patch releases.

```csharp
Console.WriteLine("Hello from the orders container");
Console.WriteLine($"Running on .NET {Environment.Version.Major}");
```

**Expected output**

```text
Hello from the orders container
Running on .NET 10
```

Publish the program with `dotnet publish -c Release -o publish` before you build the image. The Dockerfile copies that output into the image.

Requires Docker Engine and the `docker` CLI. Output is not diffed: the run depends on the local Docker daemon.
```dockerfile
FROM mcr.microsoft.com/dotnet/runtime:10.0
WORKDIR /app
COPY publish/ .
ENTRYPOINT ["dotnet", "Orders.Hello.dll"]
```

**Expected output**

```text
Hello from the orders container
Running on .NET 10
```

### Multi-stage Docker builds

A multi-stage Docker build uses one stage with the SDK to compile the app and a second stage with only the runtime to run it. The final image carries the published output and the runtime, and it leaves out the compiler and the source code. Each `FROM` line starts a new stage, and `COPY --from=build` moves files from the earlier stage. The image size is smaller than a single-stage image built from the SDK, but this example does not show the size.

Requires Docker Engine and a .NET project named `Orders.Hello` in the build context. Output is not diffed: the run depends on the local Docker daemon.
```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src
COPY . .
RUN dotnet publish Orders.Hello.csproj -c Release -o /out

FROM mcr.microsoft.com/dotnet/runtime:10.0 AS final
WORKDIR /app
COPY --from=build /out .
ENTRYPOINT ["dotnet", "Orders.Hello.dll"]
```

**Expected output**

```text
Hello from the orders container
Running on .NET 10
```

### Container security

Container security starts with the image and the runtime settings. A container should run as a non-root user, use a pinned base image tag instead of `latest`, and keep its root filesystem read-only where the app allows it. Secrets come from a secret store, not from the image or the settings file. The example checks four of these rules against a settings dictionary, the way a pipeline check might. Real scanners such as Trivy and Docker Scout inspect the image itself.

```csharp
var settings = new Dictionary<string, string>
{
    ["User"] = "app",
    ["BaseImage"] = "mcr.microsoft.com/dotnet/aspnet:10.0",
    ["RootFilesystem"] = "read-only",
    ["Secret"] = "from-key-vault"
};

bool notRoot = settings["User"] != "root";
bool pinnedTag = !settings["BaseImage"].EndsWith(":latest", StringComparison.Ordinal);
bool readOnly = settings["RootFilesystem"] == "read-only";
bool noPlainPassword = !settings.Values.Any(v => v.StartsWith("password=", StringComparison.OrdinalIgnoreCase));

void Report(string rule, bool passed) => Console.WriteLine($"{(passed ? "PASS" : "FAIL")} {rule}");

Report("runs as a non-root user", notRoot);
Report("base image tag is pinned", pinnedTag);
Report("root filesystem is read-only", readOnly);
Report("no plain-text password in settings", noPlainPassword);
```

**Expected output**

```text
PASS runs as a non-root user
PASS base image tag is pinned
PASS root filesystem is read-only
PASS no plain-text password in settings
```

### Kubernetes

Kubernetes runs containers as pods, and a Deployment keeps a set number of pods running from one template. The manifest below asks for three replicas of one image. A Service gives those pods one stable address inside the cluster. `kubectl apply` sends the manifest to the cluster, and Kubernetes makes the cluster match it. Requires a Kubernetes cluster and `kubectl` 1.30 or later. Output is not diffed: the output depends on the cluster state.
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: orders-api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: orders-api
  template:
    metadata:
      labels:
        app: orders-api
    spec:
      containers:
        - name: orders-api
          image: ghcr.io/contoso/orders-api:1.4.0
          ports:
            - containerPort: 8080
```

```bash
kubectl apply -f orders-api.yaml
```

**Expected output**

```text
deployment.apps/orders-api created
```


### Helm

Helm packages Kubernetes manifests into a chart. The chart directory holds `Chart.yaml`, which gives the chart name and versions, and a `templates` directory with the manifests. Helm fills the templates with values from `values.yaml` and any `--set` options at install time. `helm lint` checks the chart structure before you install it. This example lints a chart that has an icon, so Helm reports no recommendations.

Requires Helm 3.15 or later and a chart directory `orders` that holds `Chart.yaml` and a `templates` directory. Output is not diffed: lint messages depend on the Helm version.
```yaml
apiVersion: v2
name: orders
description: Orders API chart
type: application
version: 0.1.0
appVersion: "1.4.0"
icon: https://contoso.com/icons/orders.png
```

```bash
helm lint ./orders
```

**Expected output**

```text
==> Linting ./orders

1 chart(s) linted, 0 chart(s) failed
```

### GitHub Actions

GitHub Actions runs a workflow file when an event occurs, such as a push. Each job runs on a runner, and each step runs one action or one shell command. The workflow below builds the solution with warnings treated as errors, then runs the tests without rebuilding. A failing step stops the job, and the workflow reports the failure on the commit.

Requires a GitHub repository with Actions enabled. Output is not diffed: the run log depends on the GitHub-hosted runner.
```yaml
name: orders-ci
on:
  push:
    branches: [main]
jobs:
  build-and-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-dotnet@v4
        with:
          dotnet-version: '10.0.x'
      - run: dotnet build -warnaserror
      - run: dotnet test --no-build
```

**Expected output**

```text
build-and-test: success
```

### Azure DevOps

Azure DevOps Pipelines reads a YAML file in the repository and runs its steps on a Microsoft-hosted agent. The `UseDotNet@2` task installs the SDK on the agent. The pipeline below runs on each push to `main` and reports a job result. The structure matches the GitHub Actions workflow above, so the same build and test commands work in both systems.

Requires an Azure DevOps project with a Microsoft-hosted agent. Output is not diffed: the job result depends on the agent and the pipeline run.
```yaml
trigger:
  - main

pool:
  vmImage: ubuntu-latest

steps:
  - task: UseDotNet@2
    inputs:
      version: '10.0.x'
  - script: dotnet build -warnaserror
  - script: dotnet test --no-build
```

**Expected output**

```text
Build: Succeeded
```

### Automated testing pipelines

An automated testing pipeline runs its stages in a fixed order: restore, build, unit tests, integration tests, and publish. A stage that fails stops the pipeline, so later stages such as publish never run with broken code. The example models this rule with a list of stages and a function for each stage result. In a real pipeline, each stage is a command such as `dotnet test`, and the CI system stops at the first nonzero exit code.

```csharp
// A pipeline runs its stages in order and stops at the first failing stage.
var stages = new (string Name, Func<bool> Run)[]
{
    ("restore", () => true),
    ("build", () => true),
    ("unit tests", () => true),
    ("integration tests", () => false),
    ("publish", () => true)
};

foreach (var stage in stages)
{
    var passed = stage.Run();
    Console.WriteLine($"{stage.Name}: {(passed ? "passed" : "failed")}");
    if (!passed)
    {
        Console.WriteLine("pipeline stopped; publish skipped");
        break;
    }
}
```

**Expected output**

```text
restore: passed
build: passed
unit tests: passed
integration tests: failed
pipeline stopped; publish skipped
```

### Infrastructure as Code: Terraform

Infrastructure as Code describes cloud resources in text files that you can review, version, and apply again. Terraform reads `.tf` files written in HashiCorp Configuration Language (HCL). `terraform plan` shows the changes before they happen, and `terraform apply` makes them. `terraform validate` checks the configuration syntax and resource arguments without calling Azure. The example defines one resource group for the Azure provider.

Requires Terraform 1.9 or later, and run `terraform init -backend=false` once so Terraform downloads the `azurerm` provider. Output is not diffed: `terraform init` downloads the provider from the Terraform registry.
```hcl
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
  }
}

provider "azurerm" {
  features {}
}

resource "azurerm_resource_group" "orders" {
  name     = "rg-orders-dev"
  location = "westus2"
}
```

```bash
terraform validate
```

**Expected output**

```text
Success! The configuration is valid.
```

### Azure App Service

Azure App Service hosts web apps and APIs without server management. App Service sets `WEBSITE_SITE_NAME` for each app, so the code can report where it runs. The example reads that variable and uses a fallback when the variable is missing. You deploy a published ASP.NET Core app with `az webapp up` or a pipeline step.

Requires Azure App Service to set `WEBSITE_SITE_NAME`. Outside Azure, the example prints the fallback text.
```csharp
var siteName = Environment.GetEnvironmentVariable("WEBSITE_SITE_NAME") ?? "local machine";
Console.WriteLine($"Hosting target: {siteName}");
```

**Expected output**

```text
Hosting target: local machine
```

### Azure Functions

Azure Functions runs small units of code, called functions, in response to triggers such as a queue message or an HTTP request. The host passes the trigger data to the function method. The isolated worker model runs the function in a separate process from the host, and the host sets `FUNCTIONS_WORKER_RUNTIME` to `dotnet-isolated`. The example models a queue-triggered function as a local method, so it runs as a console app.

Requires Azure Functions Core Tools 4.x to host the function. Outside Azure, the example prints the fallback text for the worker runtime.
```csharp
// A queue-triggered function is a method that receives each message body.
var runtime = Environment.GetEnvironmentVariable("FUNCTIONS_WORKER_RUNTIME") ?? "not set";
Console.WriteLine($"worker runtime: {runtime}");

string OnQueueMessage(string body) => $"processed order {body}";

Console.WriteLine(OnQueueMessage("ORD-88"));
```

**Expected output**

```text
worker runtime: not set
processed order ORD-88
```

### Azure Container Apps

Azure Container Apps runs containers with built-in scaling, and it adds replicas when load rises. An HTTP scale rule sets a target number of concurrent requests per replica. The replica count is the number of concurrent requests divided by the target, rounded up, and kept between the minimum and maximum. The example applies that formula. Container Apps sets `CONTAINER_APP_NAME` inside each app, and the example falls back to a sample name outside Azure.

Requires Azure Container Apps to set `CONTAINER_APP_NAME`. Outside Azure, the example prints the fallback name.
```csharp
// The replica count is the concurrent requests divided by the target per replica, rounded up,
// and kept between the minimum and maximum replica counts.
int ReplicasFor(int concurrentRequests, int targetPerReplica, int minReplicas, int maxReplicas)
{
    var needed = (int)Math.Ceiling((double)concurrentRequests / targetPerReplica);
    return Math.Clamp(needed, minReplicas, maxReplicas);
}

var appName = Environment.GetEnvironmentVariable("CONTAINER_APP_NAME") ?? "orders-api";
Console.WriteLine($"{appName}: {ReplicasFor(45, 10, 1, 4)} replica(s) at 45 concurrent requests");
Console.WriteLine($"{appName}: {ReplicasFor(3, 10, 1, 4)} replica(s) at 3 concurrent requests");
```

**Expected output**

```text
orders-api: 4 replica(s) at 45 concurrent requests
orders-api: 1 replica(s) at 3 concurrent requests
```


### Azure Kubernetes Service

Azure Kubernetes Service (AKS) runs a managed Kubernetes cluster, so Azure runs the control plane and you manage the node pools and workloads. Kubernetes injects `KUBERNETES_SERVICE_HOST` into each pod, so code can detect that it runs in a cluster. A rolling update replaces pods in small groups. `maxSurge` sets how many extra pods can exist during the update, and `maxUnavailable` sets how many pods can be missing. The example prints the detection result and the pod limits for a six-replica rolling update.

```csharp
// Pods in a Kubernetes cluster receive KUBERNETES_SERVICE_HOST. Outside a cluster, the variable is not set.
var host = Environment.GetEnvironmentVariable("KUBERNETES_SERVICE_HOST");
Console.WriteLine(host is null ? "running outside a Kubernetes cluster" : "running in a Kubernetes cluster");

// Rolling update limits for six replicas with maxSurge 2 and maxUnavailable 1.
int replicas = 6, maxSurge = 2, maxUnavailable = 1;
Console.WriteLine($"during rollout: at most {replicas + maxSurge} pods, at least {replicas - maxUnavailable} ready");
```

**Expected output**

```text
running outside a Kubernetes cluster
during rollout: at most 8 pods, at least 5 ready
```

### Azure Service Bus

Azure Service Bus is a managed message broker with queues and topics. A message that a consumer fails to process returns to the queue for another attempt. After the queue reaches its `MaxDeliveryCount`, Service Bus moves the message to the dead-letter queue, where an operator can inspect it. The example simulates that delivery limit in memory. It does not call Azure, and the official SDK is `Azure.Messaging.ServiceBus`.

```csharp
// Simulates a delivery limit. The message moves to the dead-letter list after three failed attempts.
const int maxDeliveryCount = 3;
var attempts = new Dictionary<string, int>();
var deadLetter = new List<string>();

bool Process(string body) => body != "ORD-BAD"; // this handler fails for one message

foreach (var body in new[] { "ORD-1", "ORD-BAD", "ORD-2" })
{
    while (true)
    {
        attempts[body] = attempts.GetValueOrDefault(body) + 1;
        if (Process(body))
        {
            Console.WriteLine($"{body}: completed on attempt {attempts[body]}");
            break;
        }

        if (attempts[body] >= maxDeliveryCount)
        {
            deadLetter.Add(body);
            Console.WriteLine($"{body}: dead-lettered after {attempts[body]} attempts");
            break;
        }

        Console.WriteLine($"{body}: attempt {attempts[body]} failed, redelivering");
    }
}

Console.WriteLine($"dead-letter queue: {string.Join(", ", deadLetter)}");
```

**Expected output**

```text
ORD-1: completed on attempt 1
ORD-BAD: attempt 1 failed, redelivering
ORD-BAD: attempt 2 failed, redelivering
ORD-BAD: dead-lettered after 3 attempts
ORD-2: completed on attempt 1
dead-letter queue: ORD-BAD
```

### Azure Key Vault

Azure Key Vault stores secrets, keys, and certificates outside the app. An ASP.NET Core app can load Key Vault secrets into its configuration, so the code reads `OrdersDb:Password` the same way it reads any setting. An environment variable with the same name overrides the vault value, which helps during local development. The example models that lookup order. It never prints the secret value, and it logs a mask instead.

```csharp
// Lookup order: an environment variable wins over the vault secret with the same name.
var vault = new Dictionary<string, string> { ["OrdersDb:Password"] = "vault-secret-value" };
var environment = new Dictionary<string, string>();

string Resolve(string key) =>
    environment.TryGetValue(key, out var fromEnvironment) ? fromEnvironment
    : vault.TryGetValue(key, out var fromVault) ? fromVault
    : throw new KeyNotFoundException(key);

var secret = Resolve("OrdersDb:Password");
Console.WriteLine($"OrdersDb:Password loaded, length {secret.Length}");
Console.WriteLine("logged value: ***");
```

**Expected output**

```text
OrdersDb:Password loaded, length 18
logged value: ***
```

### OpenTelemetry

OpenTelemetry is a vendor-neutral standard for traces, metrics, and logs. In .NET, the application writes telemetry through the `ActivitySource` and `Meter` APIs, which are part of the base class library. The OpenTelemetry SDK package exports that data to a backend such as an OTLP collector. The example records a counter with `Meter` and reads each measurement through a `MeterListener`. The listener is created before the instrument, so it sees every measurement.

```csharp
using System.Diagnostics.Metrics;

using var listener = new MeterListener();
listener.InstrumentPublished = (instrument, l) =>
{
    if (instrument.Meter.Name == "Shop.Orders")
    {
        l.EnableMeasurementEvents(instrument);
    }
};
listener.SetMeasurementEventCallback<int>((instrument, value, tags, state) =>
    Console.WriteLine($"{instrument.Name} +{value}"));
listener.Start();

using var meter = new Meter("Shop.Orders", "1.0.0");
var placed = meter.CreateCounter<int>("orders_placed_total");
placed.Add(1);
placed.Add(2);
```

**Expected output**

```text
orders_placed_total +1
orders_placed_total +2
```

### Prometheus

Prometheus scrapes an HTTP endpoint, usually `/metrics`, at a set interval. The endpoint returns plain text in the Prometheus exposition format. Each sample line holds a metric name, optional labels in braces, and a value. The example writes that text for a counter with a `state` label. The `prometheus-net` package does this work for ASP.NET Core apps, and this example shows the format it produces.

```csharp
// Prometheus scrapes plain text. Each sample line is a metric name, labels, and a value.
var samples = new[] { ("created", 3), ("paid", 2) };

Console.WriteLine("# TYPE orders_total counter");
foreach (var (state, count) in samples)
{
    Console.WriteLine($"orders_total{{state=\"{state}\"}} {count}");
}
```

**Expected output**

```text
# TYPE orders_total counter
orders_total{state="created"} 3
orders_total{state="paid"} 2
```

### Grafana

Grafana draws dashboards from data sources such as Prometheus. An alert rule in Grafana runs a query over a time window and fires when the result crosses a threshold. The example applies an error-rate rule to two five-minute windows. It computes the rate from request and error counts, then compares it with a 5 percent threshold. The rule and the window labels match a Grafana alert on a Prometheus query.

```csharp
using System.Globalization;

// Request and error counts for two five-minute windows.
var requests = new[] { 1000, 980 };
var errors = new[] { 5, 60 };

for (int i = 0; i < requests.Length; i++)
{
    var errorRate = (double)errors[i] / requests[i];
    var state = errorRate > 0.05 ? "FIRING" : "OK";
    var percent = (errorRate * 100).ToString("F1", CultureInfo.InvariantCulture);
    Console.WriteLine($"window {i + 1}: error rate {percent}% {state}");
}
```

**Expected output**

```text
window 1: error rate 0.5% OK
window 2: error rate 6.1% FIRING
```

### Centralized logging

Centralized logging sends logs from every service to one store, such as Elasticsearch, OpenSearch, or Seq, so you can search across services. Structured logs write each event as one JSON object with named properties, so the store indexes each property. A shared `traceId` links the log lines of one request to its trace. The example writes two JSON log lines. Its anonymous objects produce the same property names that a JSON console logger uses.

```csharp
using System.Text.Json;

// One JSON object per line. A log platform can index each property.
void Log(string level, string message, string orderId) =>
    Console.WriteLine(JsonSerializer.Serialize(new { level, service = "orders", traceId = "4bf92f3577b34da6", message, orderId }));

Log("Information", "Order placed", "ORD-7");
Log("Warning", "Payment retried", "ORD-7");
```

**Expected output**

```text
{"level":"Information","service":"orders","traceId":"4bf92f3577b34da6","message":"Order placed","orderId":"ORD-7"}
{"level":"Warning","service":"orders","traceId":"4bf92f3577b34da6","message":"Payment retried","orderId":"ORD-7"}
```

### Health checks

Health checks report whether an instance is alive and whether it can serve traffic. A liveness check answers only whether the process runs. A readiness check includes dependencies such as the database and the cache. ASP.NET Core provides `AddHealthChecks` and `MapHealthChecks`. The example models readiness as the worst status among its checks, and it maps `Unhealthy` to HTTP 503 and the other statuses to HTTP 200.

```csharp
// Readiness reports the worst status among the dependency checks.
var checks = new Dictionary<string, HealthState>
{
    ["database"] = HealthState.Healthy,
    ["cache"] = HealthState.Degraded,
    ["message broker"] = HealthState.Healthy
};

var readiness = checks.Values.OrderByDescending(state => (int)state).First();
var readinessCode = readiness == HealthState.Unhealthy ? 503 : 200;

Console.WriteLine("liveness: HTTP 200 (the process is running)");
Console.WriteLine($"readiness: {readiness} -> HTTP {readinessCode}");

enum HealthState { Healthy, Degraded, Unhealthy }
```

**Expected output**

```text
liveness: HTTP 200 (the process is running)
readiness: Degraded -> HTTP 200
```


### Blue-green deployments

A blue-green deployment runs two identical environments. The live environment serves all traffic, and the idle environment receives the new version. After the idle environment passes its health checks, the router switches traffic to it. The old environment stays available, so switching back is a single routing change. The example models the switch and keeps the previous version for rollback.

```csharp
var versions = new Dictionary<string, string> { ["blue"] = "orders-v1", ["green"] = "orders-v2" };
var live = "blue";
Console.WriteLine($"traffic -> {versions[live]}");

// Deploy the new version to the idle environment and check it before the switch.
var idle = live == "blue" ? "green" : "blue";
bool idleHealthy = true; // the health checks on the idle environment pass
if (idleHealthy)
{
    live = idle;
    Console.WriteLine($"switched -> traffic now goes to {versions[live]}");
}

var previous = live == "green" ? "blue" : "green";
Console.WriteLine($"previous version kept on {previous} for rollback");
```

**Expected output**

```text
traffic -> orders-v1
switched -> traffic now goes to orders-v2
previous version kept on blue for rollback
```

### Canary deployments

A canary deployment sends a small share of traffic to the new version and watches its error rate before it sends more. A router that sends every tenth request to the canary gives it 10 percent of the traffic. If the canary's error rate passes the agreed limit, the rollout stops and the canary is removed. The example sends 1,000 simulated requests and checks the canary's error rate against a 1 percent limit.

```csharp
// Every tenth request goes to the canary, which is 10 percent of the traffic.
int total = 1000;
int canaryCount = 0;
int canaryErrors = 0;

for (int i = 1; i <= total; i++)
{
    if (i % 10 != 0)
    {
        continue;
    }

    canaryCount++;
    if (i % 50 == 0) // simulated failures in the canary
    {
        canaryErrors++;
    }
}

var errorRate = (double)canaryErrors / canaryCount;
Console.WriteLine($"canary requests: {canaryCount}, errors: {canaryErrors}");
Console.WriteLine(errorRate > 0.01 ? "rollback: canary error rate above 1%" : "promote: canary within budget");
```

**Expected output**

```text
canary requests: 100, errors: 20
rollback: canary error rate above 1%
```

### Rollback strategies

A rollback strategy returns the system to a known good release. The safe approach keeps each released version, such as an image tag or a chart version, so that a rollback redeploys an existing artifact instead of building a new one. The example keeps a release history, and it removes the failed release from that history when the health check fails. Database changes need the same care. An expand-and-contract migration keeps the old version compatible with the new schema, so the old version can run after a rollback.

```csharp
// Keep each release so that a rollback selects a known good version instead of rebuilding one.
var releases = new List<string> { "1.3.0", "1.4.0", "1.5.0" };
var current = releases[^1];
Console.WriteLine($"current release: {current}");

bool healthCheckFailed = true;
if (healthCheckFailed && releases.Count > 1)
{
    releases.RemoveAt(releases.Count - 1);
    current = releases[^1];
    Console.WriteLine($"rolled back to {current}");
}
```

**Expected output**

```text
current release: 1.5.0
rolled back to 1.4.0
```

## Common pitfalls

- Shipping the SDK image to production. The image is large, and it includes the compiler and source code. The fix is a multi-stage Docker build that copies only the published output into a runtime image.
- Running the container as root. A compromised process has root rights inside the container. The fix is a `USER` instruction that names a non-root account.
- Deploying with the `latest` tag. Two deployments of the same tag can run different images, and a rollback has no fixed version to return to. The fix is an immutable tag, such as a version number or a commit hash.
- Putting secrets in an image, a manifest, or a committed settings file. The secret leaks to everyone who can read the repository or pull the image. The fix is a secret store such as Azure Key Vault, injected at run time, followed by rotation of any secret that was exposed.
- Using one health endpoint for both liveness and readiness. An instance with a broken database keeps receiving traffic, and users see errors. The fix is a separate readiness check that includes the dependencies.
- Letting a pipeline publish after a failed test stage. Broken code reaches the registry. The symptom is a passing deployment with failing tests in the log. The fix is a stage order where publish depends on every test stage.
- Changing the database schema in a way the old version cannot read. A rollback then fails because the old code cannot use the new columns. The fix is an expand-and-contract migration that runs in two releases.
- Running a canary without a metric that stops the rollout. The canary takes its share of traffic even when it fails. The fix is an automated gate on error rate or latency that rolls back on a breach.
- Logging without a trace ID. An operator cannot connect a log line to the request that produced it. The symptom is a long search across services. The fix is to write the trace ID in every structured log entry.

## Mastery challenge

Deploy a containerized ASP.NET Core microservices application with automated testing, monitoring, and CI/CD.
