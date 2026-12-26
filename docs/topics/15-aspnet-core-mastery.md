# ASP.NET Core Mastery

## Concept

ASP.NET Core is the .NET framework for HTTP services, web APIs, real-time connections, and gRPC services. An ASP.NET Core app runs on Kestrel, a cross-platform web server that ships with the framework. Each incoming request passes through the middleware pipeline. Each middleware component can inspect or change the request, call the next component, and then inspect or change the response. The last step is an endpoint, such as a minimal API handler or a controller action.

HTTP sets the rules for each exchange. A request has a method such as `GET` or `POST`, a path, headers, and an optional body. A response has a status code, headers, and a body. ASP.NET Core binds request data to handler parameters, validates it, and serializes the return value. Dependency injection (DI) builds the services that handlers need. Configuration and the options pattern supply the settings those services read.

Security and operations build on the same pipeline. Authentication identifies the caller, and authorization decides what that caller may do. JWT bearer tokens, OAuth 2.0, and OpenID Connect supply identity from token issuers. Rate limiting and output caching control load, and background services run recurring work. OpenAPI describes the API for clients and tools.

The web examples on this page listen on `http://localhost:5080`. Start each one with `dotnet run --urls http://localhost:5080` and call it with `curl.exe` from a second terminal. Each **Expected output** block shows the response body for the request named in that use case. The gRPC example configures its own HTTP/2 listener, so it runs without the `--urls` option.

## Syntax

```text
var builder = WebApplication.CreateBuilder(args);
builder.Services.<registration-method>(<arguments>);
var app = builder.Build();
app.<middleware-or-endpoint-method>(<arguments>);
app.Run();
```

Register services on `builder.Services` before calling `Build`, because the service container is built from that collection. The `Build` call returns a `WebApplication`, which adds middleware and endpoints. Middleware runs in the order you add it. An endpoint method such as `MapGet` maps a route and HTTP method to a handler. The `Run` method starts the server and blocks until the process stops.

## Use cases

### HTTP fundamentals

HTTP separates the request method, the path, and the headers from the body. ASP.NET Core exposes these parts through `HttpRequest`. The handler below returns the method, the path, and the `Accept` header of the request it receives.

Requires ASP.NET Core project (dotnet new web).
```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGet("/http-info", (HttpRequest request) =>
    $"{request.Method} {request.Path} {request.Headers.Accept}");

app.Run();
```

Call it with `curl.exe -s -H "Accept: text/plain" http://localhost:5080/http-info`.

**Expected output**

```text
GET /http-info text/plain
```

### ASP.NET Core architecture

`WebApplicationBuilder` creates the host. The host loads configuration, sets up logging and DI, and starts Kestrel. `WebApplicationOptions.EnvironmentName` sets the hosting environment when the builder is created, and it takes precedence over the `ASPNETCORE_ENVIRONMENT` variable. The handler below reads that name from the `IHostEnvironment` service.

Requires ASP.NET Core project (dotnet new web).
```csharp
var builder = WebApplication.CreateBuilder(new WebApplicationOptions
{
    Args = args,
    EnvironmentName = Environments.Staging
});

var app = builder.Build();

app.MapGet("/", (IHostEnvironment environment) =>
    $"Environment: {environment.EnvironmentName}");

app.Run();
```

Call it with `curl.exe -s http://localhost:5080/`.

**Expected output**

```text
Environment: Staging
```

### Middleware pipeline

Each `Use` call adds a middleware component. A component writes to the response before calling `next`, and it writes again after `next` returns. Because the endpoint runs inside the pipeline, the text written after `next` appears in reverse order. The endpoint writes with `Response.WriteAsync` rather than returning a string. A returned value makes the framework set the `Content-Type` header, which fails once a middleware has started the response.

Requires ASP.NET Core project (dotnet new web).
```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.Use(async (context, next) =>
{
    await context.Response.WriteAsync("A ");
    await next(context);
    await context.Response.WriteAsync(" D");
});

app.Use(async (context, next) =>
{
    await context.Response.WriteAsync("B ");
    await next(context);
    await context.Response.WriteAsync(" C");
});

app.MapGet("/", async (HttpContext context) => await context.Response.WriteAsync("endpoint"));

app.Run();
```

Call it with `curl.exe -s http://localhost:5080/`.

**Expected output**

```text
A B endpoint C D
```

### Dependency injection

The container creates each registered service when a consumer needs it. `AddSingleton` creates one instance for the application. `AddScoped` creates one instance for each request, and `AddTransient` creates a new instance each time it is requested. The example registers an interface with a singleton and a transient class that receives the interface through its primary constructor. Primary constructors require C# 12 (.NET 8).

Requires ASP.NET Core project (dotnet new web).
```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddSingleton<IGreeter, Greeter>();
builder.Services.AddTransient<GreetingReport>();

var app = builder.Build();

app.MapGet("/", (GreetingReport report) => report.Build("Ada"));

app.Run();

public interface IGreeter
{
    string Greet(string name);
}

public class Greeter : IGreeter
{
    public string Greet(string name) => $"Hello, {name}";
}

public class GreetingReport(IGreeter greeter)
{
    public string Build(string name) => greeter.Greet(name) + "!";
}
```

Call it with `curl.exe -s http://localhost:5080/`.

**Expected output**

```text
Hello, Ada!
```

### Configuration

`WebApplicationBuilder` loads settings from `appsettings.json`, environment variables, user secrets in development, and command-line arguments. A later source overrides an earlier source that uses the same key. The example adds an in-memory source with `AddInMemoryCollection` and reads the value through `IConfiguration`. Keys use a colon to separate sections.

Requires ASP.NET Core project (dotnet new web).
```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Configuration.AddInMemoryCollection(new Dictionary<string, string?>
{
    ["Greeting:Text"] = "Hello from configuration"
});

var app = builder.Build();

app.MapGet("/", (IConfiguration configuration) => configuration["Greeting:Text"]);

app.Run();
```

Call it with `curl.exe -s http://localhost:5080/`.

**Expected output**

```text
Hello from configuration
```

### Options pattern

The options pattern binds a configuration section to a class. `Configure<T>` registers the binding, and a consumer asks for `IOptions<T>` to read the bound values. The binder converts the string `"2"` to the `int` property.

Requires ASP.NET Core project (dotnet new web).
```csharp
using Microsoft.Extensions.Options;

var builder = WebApplication.CreateBuilder(args);
builder.Configuration.AddInMemoryCollection(new Dictionary<string, string?>
{
    ["Greeting:Text"] = "Hello",
    ["Greeting:Repeat"] = "2"
});
builder.Services.Configure<GreetingOptions>(builder.Configuration.GetSection("Greeting"));

var app = builder.Build();

app.MapGet("/", (IOptions<GreetingOptions> options) =>
{
    GreetingOptions value = options.Value;
    return string.Join(" ", Enumerable.Repeat(value.Text, value.Repeat));
});

app.Run();

public class GreetingOptions
{
    public string Text { get; set; } = string.Empty;
    public int Repeat { get; set; } = 1;
}
```

Call it with `curl.exe -s http://localhost:5080/`.

**Expected output**

```text
Hello Hello
```

### Logging

`ILogger<T>` writes structured log messages. The message template names its values in braces, and the logging providers keep those named values as data. The default providers write to the console, so log lines appear in the `dotnet run` terminal. They do not appear in the `curl.exe` response. The handler logs one message and returns a fixed body.

Requires ASP.NET Core project (dotnet new web).
```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Logging.SetMinimumLevel(LogLevel.Information);

var app = builder.Build();

app.MapGet("/", (ILogger<Program> logger) =>
{
    logger.LogInformation("Request received for {Path}", "/");
    return "Logged";
});

app.Run();
```

Call it with `curl.exe -s http://localhost:5080/`. The log line `Request received for /` is written to the terminal.

**Expected output**

```text
Logged
```

### Minimal APIs

A minimal API maps a route directly to a lambda or method. ASP.NET Core binds route values to parameters by name and converts them to the parameter type. The route constraint `:int` rejects values that do not parse as integers, and the framework returns status 404 for those requests.

Requires ASP.NET Core project (dotnet new web).
```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGet("/add/{a:int}/{b:int}", (int a, int b) => a + b);

app.Run();
```

Call it with `curl.exe -s http://localhost:5080/add/3/4`.

**Expected output**

```text
7
```

### Controllers

A controller groups related actions in a class that derives from `ControllerBase`. The `[ApiController]` attribute enables automatic model validation responses and binding inference. The `[Route]` attribute sets the URL template, and `[controller]` is replaced with the class name without the `Controller` suffix. `AddControllers` and `MapControllers` register and map the controller actions.

Requires ASP.NET Core project (dotnet new web).
```csharp
using Microsoft.AspNetCore.Mvc;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();

var app = builder.Build();

app.MapControllers();

app.Run();

[ApiController]
[Route("api/[controller]")]
public class HelloController : ControllerBase
{
    [HttpGet]
    public string Get() => "Hello from controller";
}
```

Call it with `curl.exe -s http://localhost:5080/api/hello`. Routes match case-insensitively.

**Expected output**

```text
Hello from controller
```

### Model binding

Model binding copies request data into handler parameters. The attributes `[FromRoute]`, `[FromQuery]`, and `[FromHeader]` choose the source of each value. A `[FromBody]` parameter reads a JSON body, and that source requires a request body. The example below reads three sources in one request.

Requires ASP.NET Core project (dotnet new web).
```csharp
using Microsoft.AspNetCore.Mvc;

var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGet("/search/{id:int}", (
    [FromRoute] int id,
    [FromQuery] string sort,
    [FromHeader(Name = "X-Trace")] string trace) =>
    $"id={id} sort={sort} trace={trace}");

app.Run();
```

Call it with `curl.exe -s -H "X-Trace: abc" "http://localhost:5080/search/5?sort=asc"`.

**Expected output**

```text
id=5 sort=asc trace=abc
```

### Model validation

Validation attributes from `System.ComponentModel.DataAnnotations` describe the rules for a model. `[AsParameters]` binds query values to the constructor parameters of a record. `Validator.TryValidateObject` checks every property and returns the error messages in property declaration order. The `[property:]` target puts each attribute on the property, where the validator reads it.

Requires ASP.NET Core project (dotnet new web).
```csharp
using System.ComponentModel.DataAnnotations;

var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGet("/signup", ([AsParameters] Signup form) =>
{
    var results = new List<ValidationResult>();
    bool valid = Validator.TryValidateObject(
        form, new ValidationContext(form), results, validateAllProperties: true);

    return valid ? "Valid" : string.Join("; ", results.Select(r => r.ErrorMessage));
});

app.Run();

public record Signup(
    [property: Required] string? Name,
    [property: Range(18, 120)] int Age);
```

Call it with `curl.exe -s "http://localhost:5080/signup?Name=Ada&Age=36"` for a valid request. Call it with `curl.exe -s "http://localhost:5080/signup?Age=10"` for an invalid request.

**Expected output**

```text
Valid
The Name field is required.; The field Age must be between 18 and 120.
```

### Filters

An endpoint filter runs around the handler for one endpoint. It receives the invocation context and a `next` delegate. The filter can change the arguments before `next`, and it can change the result after `next` returns. The `AddEndpointFilter` extension adds a filter to a single endpoint.

Requires ASP.NET Core project (dotnet new web).
```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGet("/filtered", () => "Handler ran")
    .AddEndpointFilter(async (context, next) =>
    {
        object? result = await next(context);
        return $"Filter wrapped: {result}";
    });

app.Run();
```

Call it with `curl.exe -s http://localhost:5080/filtered`.

**Expected output**

```text
Filter wrapped: Handler ran
```

### Authentication

Authentication builds a `ClaimsPrincipal` from the request. An authentication scheme is a named handler, and `AddAuthentication` selects the default scheme. The example defines a small scheme that reads the user name from the `X-User` header. A request without that header has no identity, so `RequireAuthorization` returns status 401. The handler derives from `AuthenticationHandler<TOptions>`.

Requires ASP.NET Core project (dotnet new web).
```csharp
using System.Security.Claims;
using System.Text.Encodings.Web;
using Microsoft.AspNetCore.Authentication;
using Microsoft.Extensions.Options;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddAuthentication("Demo")
    .AddScheme<AuthenticationSchemeOptions, DemoAuthHandler>("Demo", options => { });
builder.Services.AddAuthorization();

var app = builder.Build();
app.UseAuthentication();
app.UseAuthorization();

app.MapGet("/me", (ClaimsPrincipal user) => $"Hello, {user.Identity?.Name}")
    .RequireAuthorization();

app.Run();

public class DemoAuthHandler(
    IOptionsMonitor<AuthenticationSchemeOptions> options,
    ILoggerFactory logger,
    UrlEncoder encoder)
    : AuthenticationHandler<AuthenticationSchemeOptions>(options, logger, encoder)
{
    protected override Task<AuthenticateResult> HandleAuthenticateAsync()
    {
        if (!Request.Headers.TryGetValue("X-User", out var name))
        {
            return Task.FromResult(AuthenticateResult.NoResult());
        }

        var identity = new ClaimsIdentity(
            new[] { new Claim(ClaimTypes.Name, name.ToString()) }, Scheme.Name);
        var ticket = new AuthenticationTicket(new ClaimsPrincipal(identity), Scheme.Name);
        return Task.FromResult(AuthenticateResult.Success(ticket));
    }
}
```

Run the first request without a header. Then run the second request with the header.

- `curl.exe -s -o NUL -w "%{http_code}\n" http://localhost:5080/me`
- `curl.exe -s -H "X-User: ada" http://localhost:5080/me`

**Expected output**

```text
401
Hello, ada
```

### Authorization

Authorization decides whether an authenticated caller may reach an endpoint. A policy combines requirements, such as a role check, and `AddPolicy` registers it by name. An authenticated caller without the required role gets status 403. An anonymous caller gets status 401. The handler below copies the `X-Role` header into a role claim.

Requires ASP.NET Core project (dotnet new web).
```csharp
using System.Security.Claims;
using System.Text.Encodings.Web;
using Microsoft.AspNetCore.Authentication;
using Microsoft.Extensions.Options;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddAuthentication("Demo")
    .AddScheme<AuthenticationSchemeOptions, DemoAuthHandler>("Demo", options => { });
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("Admins", policy => policy.RequireRole("admin"));
});

var app = builder.Build();
app.UseAuthentication();
app.UseAuthorization();

app.MapGet("/admin", () => "Admin area").RequireAuthorization("Admins");

app.Run();

public class DemoAuthHandler(
    IOptionsMonitor<AuthenticationSchemeOptions> options,
    ILoggerFactory logger,
    UrlEncoder encoder)
    : AuthenticationHandler<AuthenticationSchemeOptions>(options, logger, encoder)
{
    protected override Task<AuthenticateResult> HandleAuthenticateAsync()
    {
        if (!Request.Headers.TryGetValue("X-User", out var name))
        {
            return Task.FromResult(AuthenticateResult.NoResult());
        }

        var claims = new List<Claim> { new(ClaimTypes.Name, name.ToString()) };
        if (Request.Headers.TryGetValue("X-Role", out var role))
        {
            claims.Add(new Claim(ClaimTypes.Role, role.ToString()));
        }

        var identity = new ClaimsIdentity(claims, Scheme.Name);
        var ticket = new AuthenticationTicket(new ClaimsPrincipal(identity), Scheme.Name);
        return Task.FromResult(AuthenticateResult.Success(ticket));
    }
}
```

Run three requests: no headers, a user without the admin role, and an admin.

- `curl.exe -s -o NUL -w "%{http_code}\n" http://localhost:5080/admin`
- `curl.exe -s -o NUL -w "%{http_code}\n" -H "X-User: ada" -H "X-Role: user" http://localhost:5080/admin`
- `curl.exe -s -H "X-User: ada" -H "X-Role: admin" http://localhost:5080/admin`

**Expected output**

```text
401
403
Admin area
```

### JWT

A JSON Web Token (JWT) carries claims in a signed string. The bearer handler checks the signature, the issuer, the audience, and the lifetime before it accepts the token. `TokenValidationParameters` lists those checks. The `/token` endpoint issues a token for the demonstration, and the `/me` endpoint accepts only a valid token. The example signs with a symmetric key, so the key must stay secret in a real service.

Requires NuGet package `Microsoft.AspNetCore.Authentication.JwtBearer` version 10.0.7.
```csharp
using System.IdentityModel.Tokens.Jwt;
using System.Security.Claims;
using System.Text;
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.IdentityModel.Tokens;

const string SigningKey = "this-demo-key-is-at-least-32-bytes-long";
const string Issuer = "https://issuer.example";
const string Audience = "orders-api";

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidIssuer = Issuer,
            ValidateAudience = true,
            ValidAudience = Audience,
            ValidateIssuerSigningKey = true,
            IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(SigningKey)),
            ValidateLifetime = true
        };
    });
builder.Services.AddAuthorization();

var app = builder.Build();
app.UseAuthentication();
app.UseAuthorization();

app.MapGet("/token", () =>
{
    var credentials = new SigningCredentials(
        new SymmetricSecurityKey(Encoding.UTF8.GetBytes(SigningKey)),
        SecurityAlgorithms.HmacSha256);
    var token = new JwtSecurityToken(
        issuer: Issuer,
        audience: Audience,
        claims: new[] { new Claim(ClaimTypes.Name, "ada") },
        expires: DateTime.UtcNow.AddMinutes(10),
        signingCredentials: credentials);
    return new JwtSecurityTokenHandler().WriteToken(token);
});

app.MapGet("/me", (ClaimsPrincipal user) => $"Hello, {user.Identity?.Name}")
    .RequireAuthorization();

app.Run();
```

Call `/me` without a token to get status 401. Then call `/me` with the token from `/token` in the `Authorization` header. The token value changes on every call, so the second request uses a command substitution to fetch a fresh token: `curl.exe -s -H "Authorization: Bearer $(curl.exe -s http://localhost:5080/token)" http://localhost:5080/me`.

**Expected output**

```text
401
Hello, ada
```

### OAuth 2.0

OAuth 2.0 delegates sign-in to an authorization server. The application redirects the user to the authorization endpoint with its client ID, the requested scopes, and a redirect URI. The `AddOAuth` method registers a generic OAuth 2.0 provider. This example stops at the redirect, so it sends no network request to a real provider. The `/login` endpoint returns a challenge, which ASP.NET Core answers with status 302 and a `Location` header. The OAuth handler ships with the shared framework, so no extra package is needed.

Requires ASP.NET Core project (dotnet new web).
```csharp
using Microsoft.AspNetCore.Authentication;
using Microsoft.AspNetCore.Authentication.Cookies;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddAuthentication(options =>
    {
        options.DefaultScheme = CookieAuthenticationDefaults.AuthenticationScheme;
    })
    .AddCookie()
    .AddOAuth("ExampleProvider", options =>
    {
        options.ClientId = "demo-client-id";
        options.ClientSecret = "demo-client-secret";
        options.AuthorizationEndpoint = "https://login.example.test/oauth2/authorize";
        options.TokenEndpoint = "https://login.example.test/oauth2/token";
        options.CallbackPath = "/signin-example";
        options.Scope.Add("profile");
        options.SaveTokens = true;
    });
builder.Services.AddAuthorization();

var app = builder.Build();
app.UseAuthentication();
app.UseAuthorization();

app.MapGet("/login", () => Results.Challenge(
    new AuthenticationProperties { RedirectUri = "/" },
    new[] { "ExampleProvider" }));

app.MapGet("/", () => "Home");

app.Run();
```

Call it with `curl.exe -s -o NUL -w "%{http_code}\n" http://localhost:5080/login`. The response is a redirect, so the body is empty and only the status code prints.

**Expected output**

```text
302
```

### OpenID Connect

OpenID Connect (OIDC) adds an identity layer on top of OAuth 2.0. The provider returns an ID token that contains claims about the user. The handler finds the provider's endpoints from the `Authority` metadata document. This example supplies that metadata through `StaticConfigurationManager`, so the challenge sends no network request. A real service leaves the default configuration manager in place, so the handler downloads the metadata from `Authority`.

Requires NuGet package `Microsoft.AspNetCore.Authentication.OpenIdConnect` version 10.0.7.
```csharp
using Microsoft.AspNetCore.Authentication;
using Microsoft.AspNetCore.Authentication.Cookies;
using Microsoft.AspNetCore.Authentication.OpenIdConnect;
using Microsoft.IdentityModel.Protocols;
using Microsoft.IdentityModel.Protocols.OpenIdConnect;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddAuthentication(options =>
    {
        options.DefaultScheme = CookieAuthenticationDefaults.AuthenticationScheme;
        options.DefaultChallengeScheme = OpenIdConnectDefaults.AuthenticationScheme;
    })
    .AddCookie()
    .AddOpenIdConnect(OpenIdConnectDefaults.AuthenticationScheme, options =>
    {
        options.Authority = "https://login.example.test";
        options.ClientId = "demo-client-id";
        options.ClientSecret = "demo-client-secret";
        options.ResponseType = "code";
        options.CallbackPath = "/signin-oidc";
        options.ConfigurationManager = new StaticConfigurationManager<OpenIdConnectConfiguration>(
            new OpenIdConnectConfiguration
            {
                Issuer = "https://login.example.test",
                AuthorizationEndpoint = "https://login.example.test/authorize",
                TokenEndpoint = "https://login.example.test/token",
                JwksUri = "https://login.example.test/jwks"
            });
    });
builder.Services.AddAuthorization();

var app = builder.Build();
app.UseAuthentication();
app.UseAuthorization();

app.MapGet("/login", () => Results.Challenge(
    new AuthenticationProperties { RedirectUri = "/" }));

app.MapGet("/", () => "Home");

app.Run();
```

Call it with `curl.exe -s -o NUL -w "%{http_code}\n" http://localhost:5080/login`. The default challenge scheme is OpenID Connect, so the response is a redirect with status 302.

**Expected output**

```text
302
```

### API versioning

API versioning lets two versions of an endpoint share one route. The `Asp.Versioning.Http` package reads the requested version from a header, a query string, or a URL segment. This example reads the `X-Version` header and sends requests without it to version 1.0. Each version handler is mapped with `MapToApiVersion`.

Requires NuGet package `Asp.Versioning.Http` version 10.2.0.
```csharp
using Asp.Versioning;
using Asp.Versioning.Builder;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddApiVersioning(options =>
{
    options.DefaultApiVersion = new ApiVersion(1, 0);
    options.AssumeDefaultVersionWhenUnspecified = true;
    options.ApiVersionReader = new HeaderApiVersionReader("X-Version");
});

var app = builder.Build();

ApiVersionSet versionSet = app.NewApiVersionSet()
    .HasApiVersion(new ApiVersion(1, 0))
    .HasApiVersion(new ApiVersion(2, 0))
    .Build();

app.MapGet("/hello", () => "Hello v1")
    .WithApiVersionSet(versionSet)
    .MapToApiVersion(new ApiVersion(1, 0));

app.MapGet("/hello", () => "Hello v2")
    .WithApiVersionSet(versionSet)
    .MapToApiVersion(new ApiVersion(2, 0));

app.Run();
```

Call version 2 with `curl.exe -s -H "X-Version: 2.0" http://localhost:5080/hello`. A request without the header runs version 1.0.

**Expected output**

```text
Hello v2
```

### Rate limiting

The rate limiter rejects requests after a client exceeds a limit. A fixed window limiter allows `PermitLimit` requests in each `Window`. `RejectionStatusCode` sets the status for rejected requests, and the default is 503, so the example sets it to 429. `UseRateLimiter` enables the middleware, and `RequireRateLimiting` attaches a named policy to an endpoint.

Requires ASP.NET Core project (dotnet new web).
```csharp
using Microsoft.AspNetCore.RateLimiting;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddRateLimiter(options =>
{
    options.RejectionStatusCode = StatusCodes.Status429TooManyRequests;
    options.AddFixedWindowLimiter("fixed", limiter =>
    {
        limiter.PermitLimit = 2;
        limiter.Window = TimeSpan.FromMinutes(1);
        limiter.QueueLimit = 0;
    });
});

var app = builder.Build();
app.UseRateLimiter();

app.MapGet("/limited", () => "OK").RequireRateLimiting("fixed");

app.Run();
```

Run the request three times within one minute: `curl.exe -s -o NUL -w "%{http_code}\n" http://localhost:5080/limited`. The first two requests succeed, and the third is rejected.

**Expected output**

```text
200
200
429
```

### Caching

Output caching stores a generated response and serves the stored copy for matching requests. `AddOutputCache` registers the services, `UseOutputCache` enables the middleware, and `CacheOutput` marks an endpoint for caching. The handler counts its own calls, so a cached response repeats the first count.

Requires ASP.NET Core project (dotnet new web).
```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddOutputCache(options =>
{
    options.AddBasePolicy(policy => policy.Expire(TimeSpan.FromMinutes(1)));
});

var app = builder.Build();
app.UseOutputCache();

int handlerCalls = 0;
app.MapGet("/cached", () =>
{
    handlerCalls++;
    return $"Handler calls: {handlerCalls}";
}).CacheOutput();

app.Run();
```

Call it twice: `curl.exe -s http://localhost:5080/cached`. The second response comes from the cache, so the handler does not run again.

**Expected output**

```text
Handler calls: 1
Handler calls: 1
```

### Background services

A background service runs work for the lifetime of the host. It derives from `BackgroundService` and overrides `ExecuteAsync`, which receives a cancellation token that fires at shutdown. The host starts each registered hosted service with `AddHostedService`. This example sets a flag in `ExecuteAsync`, and the status endpoint reads that flag. A production worker usually loops with a `PeriodicTimer` until the token is canceled.

Requires ASP.NET Core project (dotnet new web).
```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddSingleton<WarmupState>();
builder.Services.AddHostedService<WarmupService>();

var app = builder.Build();

app.MapGet("/status", (WarmupState state) => $"Warmup complete: {state.IsComplete}");

app.Run();

public class WarmupState
{
    public bool IsComplete { get; set; }
}

public class WarmupService(WarmupState state) : BackgroundService
{
    protected override Task ExecuteAsync(CancellationToken stoppingToken)
    {
        state.IsComplete = true;
        return Task.CompletedTask;
    }
}
```

Call it with `curl.exe -s http://localhost:5080/status`.

**Expected output**

```text
Warmup complete: True
```

### SignalR

SignalR adds real-time messaging. A hub class receives calls from connected clients, and `IHubContext<THub>` lets server code send messages to clients outside a hub. `MapHub` exposes the hub at a URL. This example broadcasts a message from an HTTP endpoint to every connected client. The HTTP response confirms the call. A client receives the message through the `ReceiveMessage` method name.

Requires ASP.NET Core project (dotnet new web).
```csharp
using Microsoft.AspNetCore.SignalR;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddSignalR();

var app = builder.Build();

app.MapHub<ChatHub>("/chat");

app.MapPost("/announce", async (IHubContext<ChatHub> hub) =>
{
    await hub.Clients.All.SendAsync("ReceiveMessage", "server", "Maintenance at noon");
    return "Broadcast sent";
});

app.Run();

public class ChatHub : Hub
{
    public Task SendMessage(string user, string message) =>
        Clients.All.SendAsync("ReceiveMessage", user, message);
}
```

Call it with `curl.exe -s -X POST http://localhost:5080/announce`. A SignalR client connected to `/chat` receives the broadcast. The example does not include a client.

**Expected output**

```text
Broadcast sent
```

### gRPC

gRPC uses HTTP/2 and Protocol Buffers. The service contract lives in a `.proto` file, and the `Grpc.Tools` build step generates the base class from it. The project file lists the file with `<Protobuf Include="Protos\greet.proto" GrpcServices="Server" />`. gRPC requires HTTP/2, so the example configures Kestrel to listen with HTTP/2 on port 5080 and does not use the `--urls` option. The example calls `grpcurl`, a command-line client for gRPC, which is not run in this environment.

The contract file is `Protos\greet.proto`:

```text
syntax = "proto3";

option csharp_namespace = "GreeterDemo";

package greet;

service Greeter {
  rpc SayHello (HelloRequest) returns (HelloReply);
}

message HelloRequest {
  string name = 1;
}

message HelloReply {
  string message = 1;
}
```

Requires NuGet package `Grpc.AspNetCore` version 2.85.0.
```csharp
using Grpc.Core;
using GreeterDemo;
using Microsoft.AspNetCore.Server.Kestrel.Core;

var builder = WebApplication.CreateBuilder(args);
builder.WebHost.ConfigureKestrel(options =>
{
    options.ListenLocalhost(5080, listen => listen.Protocols = HttpProtocols.Http2);
});
builder.Services.AddGrpc();

var app = builder.Build();

app.MapGrpcService<GreeterService>();

app.Run();

public class GreeterService : Greeter.GreeterBase
{
    public override Task<HelloReply> SayHello(HelloRequest request, ServerCallContext context)
    {
        return Task.FromResult(new HelloReply { Message = $"Hello, {request.Name}" });
    }
}
```

Call it with `grpcurl -plaintext -d "{\"name\":\"Ada\"}" localhost:5080 greet.Greeter/SayHello`. The response has this form.

**Expected output**

```text
{
  "message": "Hello, Ada"
}
```

### WebSockets

WebSockets keep one TCP connection open so that the server and client can send messages in both directions. The server enables the feature with `UseWebSockets`. A request that does not use the WebSocket protocol gets a normal HTTP response. This example returns status 400 for plain HTTP requests and echoes each message for WebSocket clients.

Requires ASP.NET Core project (dotnet new web).
```csharp
using System.Net.WebSockets;

var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.UseWebSockets();

app.MapGet("/ws", async (HttpContext context) =>
{
    if (!context.WebSockets.IsWebSocketRequest)
    {
        context.Response.StatusCode = StatusCodes.Status400BadRequest;
        await context.Response.WriteAsync("Expected a WebSocket request.");
        return;
    }

    using WebSocket socket = await context.WebSockets.AcceptWebSocketAsync();
    var buffer = new byte[4096];
    WebSocketReceiveResult result = await socket.ReceiveAsync(
        new ArraySegment<byte>(buffer), CancellationToken.None);

    while (!result.CloseStatus.HasValue)
    {
        await socket.SendAsync(
            new ArraySegment<byte>(buffer, 0, result.Count),
            result.MessageType,
            result.EndOfMessage,
            CancellationToken.None);

        result = await socket.ReceiveAsync(
            new ArraySegment<byte>(buffer), CancellationToken.None);
    }

    await socket.CloseAsync(
        result.CloseStatus.Value, result.CloseStatusDescription, CancellationToken.None);
});

app.Run();
```

Call it with `curl.exe -s http://localhost:5080/ws`. curl sends a plain HTTP request, so the server returns the 400 message. A WebSocket client, such as a browser, gets the echo behavior.

**Expected output**

```text
Expected a WebSocket request.
```

### API security

API security starts with controlling which callers may reach the API and which browser origins may read its responses. Cross-Origin Resource Sharing (CORS) tells the browser which origins may call the API. The `WithOrigins` call allows one origin, and the middleware adds the `Access-Control-Allow-Origin` header only for that origin. The example prints that header with the curl `%header{}` variable.

Requires ASP.NET Core project (dotnet new web).
```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddCors(options =>
{
    options.AddPolicy("Frontend", policy =>
        policy.WithOrigins("https://app.example.com")
              .AllowAnyHeader()
              .AllowAnyMethod());
});

var app = builder.Build();
app.UseCors("Frontend");

app.MapGet("/accounts", () => "Account list");

app.Run();
```

Run the allowed origin: `curl.exe -s -o NUL -w "%header{access-control-allow-origin}\n" -H "Origin: https://app.example.com" http://localhost:5080/accounts`. Run an origin that the policy does not list: `curl.exe -s -o NUL -w "%header{access-control-allow-origin}\n" -H "Origin: https://evil.example" http://localhost:5080/accounts`. The second command prints an empty line because the header is missing. CORS limits browsers only. It does not replace authentication, which the authorization examples above cover.

**Expected output**

```text
https://app.example.com

```

### OpenAPI

OpenAPI is a standard description of an HTTP API, and it lets tools generate clients and documentation. The `AddOpenApi` and `MapOpenApi` methods build the document at `/openapi/v1.json` from the endpoint metadata. The `WithSummary` call adds a summary to one operation. The example filters the document for the summary line with `findstr`.

Requires NuGet packages `Microsoft.AspNetCore.OpenApi` version 10.0.7 and `Microsoft.OpenApi` version 2.7.5 (2.0.0, the version the first package pulls in, has a known vulnerability).
```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddOpenApi();

var app = builder.Build();

app.MapOpenApi();

app.MapGet("/products/{id:int}", (int id) => new Product(id, "Tea"))
    .WithSummary("Get a product by id");

app.Run();

public record Product(int Id, string Name);
```

Call the document with `curl.exe -s http://localhost:5080/openapi/v1.json | findstr "summary"`. The output contains the summary line from the `/products/{id}` operation.

**Expected output**

```text
        "summary": "Get a product by id",
```

### Performance optimization

Performance work in an ASP.NET Core app starts with measurement, then targets the costs that matter. This example removes reflection from JSON serialization. A `JsonSerializerContext` with `[JsonSerializable]` lets the source generator create serialization code at build time, and `TypeInfoResolverChain` puts that context first. The response body is the same either way, so the example shows configuration only. Other common measures include response compression, output caching, and async I/O on every endpoint.

Requires ASP.NET Core project (dotnet new web).
```csharp
using System.Text.Json.Serialization;

var builder = WebApplication.CreateBuilder(args);
builder.Services.ConfigureHttpJsonOptions(options =>
{
    options.SerializerOptions.TypeInfoResolverChain.Insert(0, AppJsonContext.Default);
});

var app = builder.Build();

app.MapGet("/product", () => new Product(1, "Tea"));

app.Run();

public record Product(int Id, string Name);

[JsonSerializable(typeof(Product))]
public partial class AppJsonContext : JsonSerializerContext
{
}
```

Call it with `curl.exe -s http://localhost:5080/product`.

**Expected output**

```text
{"id":1,"name":"Tea"}
```

## Common pitfalls

- Calling `UseAuthorization` before `UseAuthentication`, or placing either after the endpoint maps. Symptom: every request gets status 401 or 403, even with valid credentials, because the identity is not set when authorization runs. Fix: call `UseAuthentication`, then `UseAuthorization`, both before the `Map` calls.
- Injecting a scoped service into a singleton. Symptom: an `InvalidOperationException` at startup in the Development environment, which names the lifetimes that conflict. Fix: give the consumer the same or a shorter lifetime, or ask for an `IServiceScopeFactory` and create a scope for each unit of work.
- Blocking on a task with `.Result` or `.Wait()` inside an endpoint. Symptom: requests slow down under load and the thread pool runs out of threads. Fix: `await` the task and make the handler `async`.
- Reading settings with `IOptions<T>` when the settings change at run time. Symptom: edits to `appsettings.json` do not take effect until the process restarts. Fix: inject `IOptionsMonitor<T>` to receive changes.
- Caching a response that depends on the caller. Symptom: one user receives another user's data from the output cache. Fix: vary the cache policy by user, or do not cache endpoints that return user-specific data.
- Adding `RequireRateLimiting` without calling `UseRateLimiter`. Symptom: the limit is never enforced, and every request returns status 200. Fix: call `UseRateLimiter` in the pipeline before the endpoints.
- Accepting any JWT issuer or audience. Symptom: a token from another system with a valid signature authenticates. Fix: set `ValidateIssuer`, `ValidateAudience`, and `ValidateLifetime` to true, and set the expected values.
- Storing the signing key or client secret in source code or `appsettings.json`. Symptom: anyone with the repository can issue tokens or impersonate the client. Fix: load the value from user secrets in development and from a secret store such as Azure Key Vault in production.
- Expecting a CORS policy to protect the API from other clients. Symptom: `curl.exe` and server-to-server calls ignore CORS, so they still reach the endpoint. Fix: use authentication and authorization for access control, and use CORS only to control browser access.
- Calling `Build` and then adding services. Symptom: the new service is not resolved, and the handler fails with a missing service error. Fix: register every service on `builder.Services` before calling `Build`.

## Mastery challenge

Build a secure, scalable REST API with authentication, authorization, caching, and observability.
