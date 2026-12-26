# Design Patterns and Principles

## Concept

A design pattern is a named solution to a design problem that recurs across programs. Each pattern names the roles its classes play and the way they collaborate. The Gang of Four catalog groups patterns into three families. Creational patterns control how objects are made. Structural patterns control how classes and objects are composed. Behavioral patterns control how objects communicate and divide work. Knowing the names lets a team discuss a design in a few words, but the name is less important than the problem it solves.

Principles guide the choice of pattern. SOLID gives five rules for classes and their dependencies. DRY, KISS, and YAGNI limit the amount of code and the number of abstractions you write. Dependency inversion and dependency injection (DI) decide which way source code dependencies point, and inversion of control (IoC) describes who calls whom. Architectural styles such as Clean Architecture, Hexagonal Architecture, and Onion Architecture apply these rules to a whole application. Domain-Driven Design (DDD), CQRS, and Event Sourcing shape the domain model, the read and write paths, and how state is stored.

A pattern adds classes, interfaces, and indirection. That cost pays off only when the design has a real variation point, such as a second payment provider or a rule that changes often. Add a pattern when the code needs it, not when a diagram suggests it. A short program that uses the simplest correct code is often the better design.

The examples on this page are console programs. Each one shows a single pattern or principle with a small domain, prints results that you can check by hand, and needs no other file. The `Microsoft.Extensions.DependencyInjection` example is the only one that uses a NuGet package.

## Syntax

```text
public sealed class <class-name> : <interface-name> { ... }
public abstract class <base-class-name> { protected abstract <return-type> <method-name>(<parameters>); }
public interface <interface-name> { <return-type> <member-name>(<parameters>); }
private static readonly Lazy<<type-name>> <field-name> = new(() => new <type-name>());
```

Most patterns in this topic use an interface or an abstract base class as the variation point. A concrete class implements the interface or derives from the base class and supplies the varying behavior. `sealed` on a leaf class stops further derivation, which keeps the variation point under the control of the owner. A `Lazy<T>` field creates its value on first use, and it is thread-safe by default.

## Use cases

### `Singleton`

The Singleton pattern makes sure that a class has one instance and gives code a single access point to it. The constructor is private, so callers cannot create another instance. `Lazy<T>` creates the instance on first access and makes that creation thread-safe. Use a singleton for state that the whole process shares, such as configuration that loads once. Avoid it for mutable state that tests need to reset.

```csharp
AppSettings first = AppSettings.Instance;
AppSettings second = AppSettings.Instance;
first.Retries = 5;

Console.WriteLine($"Same instance: {ReferenceEquals(first, second)}");
Console.WriteLine($"Retries seen through second: {second.Retries}");

public sealed class AppSettings
{
    private static readonly Lazy<AppSettings> instance = new(() => new AppSettings());

    private AppSettings()
    {
    }

    public static AppSettings Instance => instance.Value;

    public int Retries { get; set; } = 3;
}
```

**Expected output**

```text
Same instance: True
Retries seen through second: 5
```

### Factory Method

The Factory Method pattern lets a base class define an algorithm that needs an object, and lets each subclass choose which concrete object to create. The base class calls an abstract creation method, and the subclass overrides it. This example has a notification service that creates an email or an SMS sender, and the base class sends the message the same way for both.

```csharp
NotificationService[] services = { new EmailService(), new SmsService() };
foreach (NotificationService service in services)
{
    Console.WriteLine(service.Notify("Order shipped"));
}

public interface INotification
{
    string Send(string message);
}

public sealed class EmailNotification : INotification
{
    public string Send(string message) => $"Email: {message}";
}

public sealed class SmsNotification : INotification
{
    public string Send(string message) => $"SMS: {message}";
}

public abstract class NotificationService
{
    protected abstract INotification CreateNotification();

    public string Notify(string message) => CreateNotification().Send(message);
}

public sealed class EmailService : NotificationService
{
    protected override INotification CreateNotification() => new EmailNotification();
}

public sealed class SmsService : NotificationService
{
    protected override INotification CreateNotification() => new SmsNotification();
}
```

**Expected output**

```text
Email: Order shipped
SMS: Order shipped
```

### Abstract Factory

The Abstract Factory pattern creates families of related objects that belong together, such as a light button with a light checkbox. The client asks a factory for each part and never names a concrete class. Switching the factory switches the whole family. This example builds two widget families from one interface and renders each one.

```csharp
IWidgetFactory[] factories = { new LightWidgetFactory(), new DarkWidgetFactory() };
foreach (IWidgetFactory factory in factories)
{
    Console.WriteLine($"{factory.CreateButton().Render()} {factory.CreateCheckbox().Render()}");
}

public interface IButton
{
    string Render();
}

public interface ICheckbox
{
    string Render();
}

public interface IWidgetFactory
{
    IButton CreateButton();

    ICheckbox CreateCheckbox();
}

public sealed class LightButton : IButton
{
    public string Render() => "[light button]";
}

public sealed class LightCheckbox : ICheckbox
{
    public string Render() => "[light checkbox]";
}

public sealed class DarkButton : IButton
{
    public string Render() => "[dark button]";
}

public sealed class DarkCheckbox : ICheckbox
{
    public string Render() => "[dark checkbox]";
}

public sealed class LightWidgetFactory : IWidgetFactory
{
    public IButton CreateButton() => new LightButton();

    public ICheckbox CreateCheckbox() => new LightCheckbox();
}

public sealed class DarkWidgetFactory : IWidgetFactory
{
    public IButton CreateButton() => new DarkButton();

    public ICheckbox CreateCheckbox() => new DarkCheckbox();
}
```

**Expected output**

```text
[light button] [light checkbox]
[dark button] [dark checkbox]
```

### Builder

The Builder pattern builds a complex object one step at a time. Each setter returns the builder, so the caller can chain calls. A final `Build` method checks the parts and returns an immutable result. The example builds an HTTP request as a record. The record stores a copy of the headers, so later changes to the builder do not change the built request. The record syntax needs C# 9 (.NET 5).

```csharp
HttpRequest request = new HttpRequestBuilder("https://example.test/orders")
    .Method("POST")
    .Header("Accept", "application/json")
    .Header("X-Trace", "abc")
    .Build();

Console.WriteLine($"{request.Method} {request.Url}");
Console.WriteLine($"Headers: {request.Headers.Count}");
Console.WriteLine($"Accept: {request.Headers["Accept"]}");

public sealed record HttpRequest(string Method, string Url, IReadOnlyDictionary<string, string> Headers);

public sealed class HttpRequestBuilder
{
    private readonly string _url;
    private readonly Dictionary<string, string> _headers = new();
    private string _method = "GET";

    public HttpRequestBuilder(string url)
    {
        _url = url;
    }

    public HttpRequestBuilder Method(string method)
    {
        _method = method;
        return this;
    }

    public HttpRequestBuilder Header(string name, string value)
    {
        _headers[name] = value;
        return this;
    }

    public HttpRequest Build() => new(_method, _url, new Dictionary<string, string>(_headers));
}
```

**Expected output**

```text
POST https://example.test/orders
Headers: 2
Accept: application/json
```

### Prototype

The Prototype pattern creates a new object by copying an existing one, so the caller does not need to know the class's constructor details. The copy must decide how deep to go. A shallow copy shares mutable references, such as a list, with the original. This example defines a `Clone` method that copies the title and makes a new list for the tags, so the two documents stay independent.

```csharp
var template = new Document("Invoice", new List<string> { "finance" });
Document copy = template.Clone();
copy.Title = "Invoice copy";
copy.Tags.Add("draft");

Console.WriteLine($"Template: {template.Title} [{string.Join(", ", template.Tags)}]");
Console.WriteLine($"Copy: {copy.Title} [{string.Join(", ", copy.Tags)}]");

public sealed class Document
{
    public Document(string title, List<string> tags)
    {
        Title = title;
        Tags = tags;
    }

    public string Title { get; set; }

    public List<string> Tags { get; }

    public Document Clone() => new(Title, new List<string>(Tags));
}
```

**Expected output**

```text
Template: Invoice [finance]
Copy: Invoice copy [finance, draft]
```

### Adapter

The Adapter pattern wraps an object with an interface that the client expects, so an incompatible class can join the design. Here a legacy writer has a `WriteLine` method, and the application expects an `ILogger` with a `Log` method that takes a level. The adapter converts the call and keeps the legacy class unchanged.

```csharp
ILogger logger = new LegacyLoggerAdapter(new LegacyTextWriter());
logger.Log("INFO", "Adapter connected");

public interface ILogger
{
    void Log(string level, string message);
}

public sealed class LegacyTextWriter
{
    public void WriteLine(string line)
    {
        Console.WriteLine(line);
    }
}

public sealed class LegacyLoggerAdapter : ILogger
{
    private readonly LegacyTextWriter _writer;

    public LegacyLoggerAdapter(LegacyTextWriter writer)
    {
        _writer = writer;
    }

    public void Log(string level, string message) => _writer.WriteLine($"[{level}] {message}");
}
```

**Expected output**

```text
[INFO] Adapter connected
```

### Bridge

The Bridge pattern separates an abstraction from its implementation so that the two can vary independently. The shape hierarchy changes with the kind of shape, and the renderer hierarchy changes with the output format. Without a bridge, each shape would need a class for each renderer, and the count of classes would grow as the product of the two hierarchies. This example combines two shapes with two renderers without a new class for each pair.

```csharp
Shape[] shapes = { new Circle(new VectorRenderer(), 2), new Circle(new RasterRenderer(), 3) };
foreach (Shape shape in shapes)
{
    Console.WriteLine(shape.Draw());
}

public interface IRenderer
{
    string DrawCircle(int radius);
}

public sealed class VectorRenderer : IRenderer
{
    public string DrawCircle(int radius) => $"Vector circle r={radius}";
}

public sealed class RasterRenderer : IRenderer
{
    public string DrawCircle(int radius) => $"Raster circle r={radius}";
}

public abstract class Shape
{
    protected Shape(IRenderer renderer)
    {
        Renderer = renderer;
    }

    protected IRenderer Renderer { get; }

    public abstract string Draw();
}

public sealed class Circle : Shape
{
    private readonly int _radius;

    public Circle(IRenderer renderer, int radius) : base(renderer)
    {
        _radius = radius;
    }

    public override string Draw() => Renderer.DrawCircle(_radius);
}
```

**Expected output**

```text
Vector circle r=2
Raster circle r=3
```

### Composite

The Composite pattern treats single objects and groups of objects through one interface. A folder holds files and other folders, and its size is the sum of its children's sizes. Code that asks for a size does not need to check whether the item is a file or a folder. The recursion stops at the leaves, which are files.

```csharp
var root = new FolderItem("root");
var docs = new FolderItem("docs");
docs.Add(new FileItem("a.txt", 120));
docs.Add(new FileItem("b.txt", 80));
root.Add(docs);
root.Add(new FileItem("readme.md", 40));

Console.WriteLine($"{root.Name}: {root.Size} bytes");
Console.WriteLine($"{docs.Name}: {docs.Size} bytes");

public abstract class FileSystemItem
{
    protected FileSystemItem(string name)
    {
        Name = name;
    }

    public string Name { get; }

    public abstract long Size { get; }
}

public sealed class FileItem : FileSystemItem
{
    private readonly long _size;

    public FileItem(string name, long size) : base(name)
    {
        _size = size;
    }

    public override long Size => _size;
}

public sealed class FolderItem : FileSystemItem
{
    private readonly List<FileSystemItem> _children = new();

    public FolderItem(string name) : base(name)
    {
    }

    public void Add(FileSystemItem item) => _children.Add(item);

    public override long Size => _children.Sum(child => child.Size);
}
```

**Expected output**

```text
root: 240 bytes
docs: 200 bytes
```

### Decorator

The Decorator pattern adds behavior to an object by wrapping it in another object that implements the same interface. Each decorator calls the wrapped object and changes the result. Decorators stack in any order, so the client gets the combined behavior without a subclass for each combination. This example adds milk and syrup to an espresso and prints the combined description and cost.

```csharp
ICoffee coffee = new SyrupDecorator(new MilkDecorator(new Espresso()));
Console.WriteLine(coffee.Description);
Console.WriteLine($"Cost: {coffee.Cost}");

public interface ICoffee
{
    string Description { get; }

    int Cost { get; }
}

public sealed class Espresso : ICoffee
{
    public string Description => "Espresso";

    public int Cost => 3;
}

public abstract class CoffeeDecorator : ICoffee
{
    protected CoffeeDecorator(ICoffee inner)
    {
        Inner = inner;
    }

    protected ICoffee Inner { get; }

    public virtual string Description => Inner.Description;

    public virtual int Cost => Inner.Cost;
}

public sealed class MilkDecorator : CoffeeDecorator
{
    public MilkDecorator(ICoffee inner) : base(inner)
    {
    }

    public override string Description => $"{Inner.Description} + milk";

    public override int Cost => Inner.Cost + 1;
}

public sealed class SyrupDecorator : CoffeeDecorator
{
    public SyrupDecorator(ICoffee inner) : base(inner)
    {
    }

    public override string Description => $"{Inner.Description} + syrup";

    public override int Cost => Inner.Cost + 2;
}
```

**Expected output**

```text
Espresso + milk + syrup
Cost: 6
```

### Facade

The Facade pattern gives a simple entry point to a group of subsystem classes. The client calls one method, and the facade calls the subsystems in the right order. The subsystems stay available to code that needs finer control. This example starts a home theater with one call to `WatchMovie`, which turns on three devices and sets the volume.

```csharp
var theater = new HomeTheaterFacade(new Projector(), new Amplifier(), new DvdPlayer());
theater.WatchMovie("Inception");

public sealed class Projector
{
    public void On() => Console.WriteLine("Projector on");
}

public sealed class Amplifier
{
    public void On() => Console.WriteLine("Amplifier on");

    public void SetVolume(int level) => Console.WriteLine($"Volume {level}");
}

public sealed class DvdPlayer
{
    public void Play(string title) => Console.WriteLine($"Playing {title}");
}

public sealed class HomeTheaterFacade
{
    private readonly Projector _projector;
    private readonly Amplifier _amplifier;
    private readonly DvdPlayer _dvd;

    public HomeTheaterFacade(Projector projector, Amplifier amplifier, DvdPlayer dvd)
    {
        _projector = projector;
        _amplifier = amplifier;
        _dvd = dvd;
    }

    public void WatchMovie(string title)
    {
        _projector.On();
        _amplifier.On();
        _amplifier.SetVolume(5);
        _dvd.Play(title);
    }
}
```

**Expected output**

```text
Projector on
Amplifier on
Volume 5
Playing Inception
```

### Proxy

The Proxy pattern gives a client a stand-in object that has the same interface as the real object. The proxy controls access to the real object. A lazy proxy delays creation of an expensive object until the first call. This example loads a photo only when `Show` is first called, so the "Loading" line appears after "Proxy created" and only once.

```csharp
IImage image = new LazyImageProxy("photo.jpg");
Console.WriteLine("Proxy created");
Console.WriteLine(image.Show());
Console.WriteLine(image.Show());

public interface IImage
{
    string Show();
}

public sealed class RealImage : IImage
{
    private readonly string _path;

    public RealImage(string path)
    {
        _path = path;
        Console.WriteLine($"Loading {_path}");
    }

    public string Show() => $"Showing {_path}";
}

public sealed class LazyImageProxy : IImage
{
    private readonly string _path;
    private RealImage? _real;

    public LazyImageProxy(string path)
    {
        _path = path;
    }

    public string Show()
    {
        _real ??= new RealImage(_path);
        return _real.Show();
    }
}
```

**Expected output**

```text
Proxy created
Loading photo.jpg
Showing photo.jpg
Showing photo.jpg
```

### Flyweight

The Flyweight pattern shares the state that many objects have in common, so each object stores only what differs. A factory keeps one shared object for each combination of shared values. This example creates 1,001 trees, but only two tree-type objects exist, because the trees share the type name and color.

```csharp
var factory = new TreeTypeFactory();
var forest = new List<Tree>();
for (int i = 0; i < 1000; i++)
{
    forest.Add(new Tree(i, i * 2, factory.Get("Oak", "Green")));
}
forest.Add(new Tree(0, 0, factory.Get("Pine", "Dark green")));

Console.WriteLine($"Trees: {forest.Count}");
Console.WriteLine($"Shared type objects: {factory.Count}");
Console.WriteLine($"Same oak type: {ReferenceEquals(forest[0].Type, forest[999].Type)}");

public sealed class TreeType
{
    public TreeType(string name, string color)
    {
        Name = name;
        Color = color;
    }

    public string Name { get; }

    public string Color { get; }
}

public sealed class TreeTypeFactory
{
    private readonly Dictionary<string, TreeType> _types = new();

    public int Count => _types.Count;

    public TreeType Get(string name, string color)
    {
        string key = $"{name}|{color}";
        if (!_types.TryGetValue(key, out TreeType? type))
        {
            type = new TreeType(name, color);
            _types[key] = type;
        }

        return type;
    }
}

public sealed class Tree
{
    public Tree(int x, int y, TreeType type)
    {
        X = x;
        Y = y;
        Type = type;
    }

    public int X { get; }

    public int Y { get; }

    public TreeType Type { get; }
}
```

**Expected output**

```text
Trees: 1001
Shared type objects: 2
Same oak type: True
```

### Strategy

The Strategy pattern puts each algorithm behind a common interface, so the caller can choose one at run time. The client holds the interface and does not branch on the algorithm type. Adding a new discount means adding a class, not editing the code that applies discounts. This example applies three strategies to the same price of 200.

```csharp
IDiscountStrategy[] strategies = { new NoDiscount(), new PercentDiscount(10), new FlatDiscount(15) };
foreach (IDiscountStrategy strategy in strategies)
{
    Console.WriteLine(strategy.Apply(200));
}

public interface IDiscountStrategy
{
    int Apply(int amount);
}

public sealed class NoDiscount : IDiscountStrategy
{
    public int Apply(int amount) => amount;
}

public sealed class PercentDiscount : IDiscountStrategy
{
    private readonly int _percent;

    public PercentDiscount(int percent)
    {
        _percent = percent;
    }

    public int Apply(int amount) => amount - amount * _percent / 100;
}

public sealed class FlatDiscount : IDiscountStrategy
{
    private readonly int _off;

    public FlatDiscount(int off)
    {
        _off = off;
    }

    public int Apply(int amount) => Math.Max(0, amount - _off);
}
```

**Expected output**

```text
200
180
185
```

### Observer

The Observer pattern lets a subject notify a set of observers when its state changes. The subject knows only the observer interface, so observers can be added or removed without changing the subject. This example subscribes two dashboards to a price feed and publishes one price to both. The `event` keyword gives the same behavior with less code, and the delegates topic covers it.

```csharp
var feed = new PriceFeed();
feed.Subscribe(new PrintingObserver("Dashboard"));
feed.Subscribe(new PrintingObserver("Alerts"));
feed.Publish("MSFT", 410);

public interface IPriceObserver
{
    void OnPriceChanged(string symbol, int price);
}

public sealed class PriceFeed
{
    private readonly List<IPriceObserver> _observers = new();

    public void Subscribe(IPriceObserver observer) => _observers.Add(observer);

    public void Publish(string symbol, int price)
    {
        foreach (IPriceObserver observer in _observers)
        {
            observer.OnPriceChanged(symbol, price);
        }
    }
}

public sealed class PrintingObserver : IPriceObserver
{
    private readonly string _name;

    public PrintingObserver(string name)
    {
        _name = name;
    }

    public void OnPriceChanged(string symbol, int price) => Console.WriteLine($"{_name} sees {symbol} = {price}");
}
```

**Expected output**

```text
Dashboard sees MSFT = 410
Alerts sees MSFT = 410
```

### Command

The Command pattern turns a request into an object. The object holds the data needed to run the request, and it can run later, be logged, or be reversed. This example wraps two text edits in command objects, stores them on a stack, and undoes the last one.

```csharp
var document = new TextDocument();
var history = new Stack<ICommand>();
ICommand[] commands = { new AppendTextCommand(document, "Hello"), new AppendTextCommand(document, ", world") };

foreach (ICommand command in commands)
{
    command.Execute();
    history.Push(command);
}

Console.WriteLine(document.Text);
history.Pop().Undo();
Console.WriteLine(document.Text);

public interface ICommand
{
    void Execute();

    void Undo();
}

public sealed class TextDocument
{
    public string Text { get; set; } = "";
}

public sealed class AppendTextCommand : ICommand
{
    private readonly TextDocument _document;
    private readonly string _suffix;

    public AppendTextCommand(TextDocument document, string suffix)
    {
        _document = document;
        _suffix = suffix;
    }

    public void Execute() => _document.Text += _suffix;

    public void Undo() => _document.Text = _document.Text[..^_suffix.Length];
}
```

**Expected output**

```text
Hello, world
Hello
```

### Mediator

The Mediator pattern centralizes how a group of objects talks to each other. Each object sends its messages to the mediator, and the mediator decides who receives them. Objects no longer hold references to each other, so adding a participant does not change the others. This example runs a chat room where each user sends a message to the room, and the room delivers it to everyone else.

```csharp
var room = new ChatRoom();
var ada = new ChatUser("Ada");
var grace = new ChatUser("Grace");
var linus = new ChatUser("Linus");

room.Join(ada);
room.Join(grace);
room.Join(linus);
ada.Say("Compiler ready?");

public interface IChatMediator
{
    void Join(ChatUser user);

    void Send(string from, string message);
}

public sealed class ChatRoom : IChatMediator
{
    private readonly List<ChatUser> _users = new();

    public void Join(ChatUser user)
    {
        _users.Add(user);
        user.Attach(this);
    }

    public void Send(string from, string message)
    {
        foreach (ChatUser user in _users)
        {
            if (user.Name != from)
            {
                user.Receive(from, message);
            }
        }
    }
}

public sealed class ChatUser
{
    private IChatMediator? _mediator;

    public ChatUser(string name)
    {
        Name = name;
    }

    public string Name { get; }

    public void Attach(IChatMediator mediator) => _mediator = mediator;

    public void Say(string message) => _mediator?.Send(Name, message);

    public void Receive(string from, string message) => Console.WriteLine($"{Name} received from {from}: {message}");
}
```

**Expected output**

```text
Grace received from Ada: Compiler ready?
Linus received from Ada: Compiler ready?
```

### State

The State pattern moves the behavior of each state into its own class. Each state decides which transitions are allowed and returns the next state. The order object never checks its current status in a large `switch`. This example moves an order from `New` to `Paid` to `Shipped`, and it rejects a shipment before payment.

```csharp
IOrderState state = new NewState();
state = state.Ship();
state = state.Pay();
state = state.Ship();
Console.WriteLine($"Final state: {state.Name}");

public interface IOrderState
{
    string Name { get; }

    IOrderState Pay();

    IOrderState Ship();
}

public sealed class NewState : IOrderState
{
    public string Name => "New";

    public IOrderState Pay() => new PaidState();

    public IOrderState Ship()
    {
        Console.WriteLine("Cannot ship an unpaid order");
        return this;
    }
}

public sealed class PaidState : IOrderState
{
    public string Name => "Paid";

    public IOrderState Pay()
    {
        Console.WriteLine("Already paid");
        return this;
    }

    public IOrderState Ship() => new ShippedState();
}

public sealed class ShippedState : IOrderState
{
    public string Name => "Shipped";

    public IOrderState Pay()
    {
        Console.WriteLine("Already paid");
        return this;
    }

    public IOrderState Ship()
    {
        Console.WriteLine("Already shipped");
        return this;
    }
}
```

**Expected output**

```text
Cannot ship an unpaid order
Final state: Shipped
```

### Template Method

The Template Method pattern defines the steps of an algorithm in a base class and lets subclasses fill in some of them. The base method fixes the order of the steps, and subclasses override only the varying parts. This example prints a report with a fixed header, body, and footer. The subclasses supply the body, and one subclass also changes the footer.

```csharp
new SalesReport().Print();
new InventoryReport().Print();

public abstract class ReportGenerator
{
    public void Print()
    {
        Console.WriteLine(Header());
        foreach (string line in Lines())
        {
            Console.WriteLine(line);
        }

        Console.WriteLine(Footer());
    }

    protected virtual string Header() => "== Report ==";

    protected virtual string Footer() => "== End ==";

    protected abstract IEnumerable<string> Lines();
}

public sealed class SalesReport : ReportGenerator
{
    protected override IEnumerable<string> Lines()
    {
        yield return "Sales: 120";
        yield return "Returns: 4";
    }
}

public sealed class InventoryReport : ReportGenerator
{
    protected override IEnumerable<string> Lines() => new[] { "Widgets: 9" };

    protected override string Footer() => "== Inventory end ==";
}
```

**Expected output**

```text
== Report ==
Sales: 120
Returns: 4
== End ==
== Report ==
Widgets: 9
== Inventory end ==
```

### Chain of Responsibility

The Chain of Responsibility pattern passes a request along a chain of handlers. Each handler either handles the request or passes it to the next handler. The sender does not need to know which handler finishes the work. This example routes a purchase approval to the first approver whose limit covers the amount.

```csharp
ApprovalHandler chain = new TeamLead();
chain.SetNext(new Manager()).SetNext(new Director());

Console.WriteLine(chain.Handle(500));
Console.WriteLine(chain.Handle(5000));
Console.WriteLine(chain.Handle(500000));

public abstract class ApprovalHandler
{
    private ApprovalHandler? _next;

    public ApprovalHandler SetNext(ApprovalHandler next)
    {
        _next = next;
        return next;
    }

    public virtual string Handle(int amount) => _next is null ? "Rejected: no approver" : _next.Handle(amount);
}

public sealed class TeamLead : ApprovalHandler
{
    public override string Handle(int amount) => amount <= 1000 ? $"Team lead approved {amount}" : base.Handle(amount);
}

public sealed class Manager : ApprovalHandler
{
    public override string Handle(int amount) => amount <= 10000 ? $"Manager approved {amount}" : base.Handle(amount);
}

public sealed class Director : ApprovalHandler
{
    public override string Handle(int amount) => amount <= 100000 ? $"Director approved {amount}" : base.Handle(amount);
}
```

**Expected output**

```text
Team lead approved 500
Manager approved 5000
Rejected: no approver
```

### Visitor

The Visitor pattern adds new operations to a set of classes without changing the classes. Each element accepts a visitor and calls the visitor method that matches its own type. This double dispatch lets one visitor work on each concrete type. This example describes and measures two shapes with two visitors. Adding a new operation needs a new visitor class, and the shape classes stay the same.

```csharp
IShape[] shapes = { new Circle(2), new Rectangle(3, 4) };
var area = new AreaVisitor();
var describe = new DescribeVisitor();

foreach (IShape shape in shapes)
{
    Console.WriteLine($"{shape.Accept(describe)}, area {shape.Accept(area)}");
}

public interface IShape
{
    T Accept<T>(IShapeVisitor<T> visitor);
}

public interface IShapeVisitor<T>
{
    T VisitCircle(Circle circle);

    T VisitRectangle(Rectangle rectangle);
}

public sealed class Circle : IShape
{
    public Circle(int radius)
    {
        Radius = radius;
    }

    public int Radius { get; }

    public T Accept<T>(IShapeVisitor<T> visitor) => visitor.VisitCircle(this);
}

public sealed class Rectangle : IShape
{
    public Rectangle(int width, int height)
    {
        Width = width;
        Height = height;
    }

    public int Width { get; }

    public int Height { get; }

    public T Accept<T>(IShapeVisitor<T> visitor) => visitor.VisitRectangle(this);
}

public sealed class AreaVisitor : IShapeVisitor<int>
{
    public int VisitCircle(Circle circle) => 3 * circle.Radius * circle.Radius;

    public int VisitRectangle(Rectangle rectangle) => rectangle.Width * rectangle.Height;
}

public sealed class DescribeVisitor : IShapeVisitor<string>
{
    public string VisitCircle(Circle circle) => $"Circle radius {circle.Radius}";

    public string VisitRectangle(Rectangle rectangle) => $"Rectangle {rectangle.Width} x {rectangle.Height}";
}
```

**Expected output**

```text
Circle radius 2, area 12
Rectangle 3 x 4, area 12
```

### SOLID

SOLID is five principles for class design. Single responsibility says a class has one reason to change. Open/closed says code grows by adding classes, not by editing tested ones. Liskov substitution says a subtype can replace its base type without breaking callers. Interface segregation says clients depend only on the members they use. Dependency inversion says high-level code depends on abstractions. This program shows each principle in a few lines. The comments name the principle that each type follows.

```csharp
var checkout = new Checkout(new TenPercentOff());
Console.WriteLine(new Checkout(new NoDiscount()).Price(new[] { 100, 100 }));
Console.WriteLine(checkout.Price(new[] { 100, 100 }));

IMessageSource source = new FixedSource();
IMessageSink sink = new ConsoleSink();
sink.Accept(source.Next());

// Single responsibility: this class only adds up line totals.
public sealed class LineTotal
{
    public int Sum(IEnumerable<int> lines) => lines.Sum();
}

// Open/closed and Liskov: each rule is a new class, and every rule returns at most the amount it receives.
public interface IDiscountRule
{
    int Apply(int amount);
}

public sealed class NoDiscount : IDiscountRule
{
    public int Apply(int amount) => amount;
}

public sealed class TenPercentOff : IDiscountRule
{
    public int Apply(int amount) => amount - amount / 10;
}

// Interface segregation: the source and the sink are separate, small interfaces.
public interface IMessageSource
{
    string Next();
}

public interface IMessageSink
{
    void Accept(string message);
}

public sealed class FixedSource : IMessageSource
{
    public string Next() => "order received";
}

public sealed class ConsoleSink : IMessageSink
{
    public void Accept(string message) => Console.WriteLine(message);
}

// Dependency inversion: the checkout depends on the IDiscountRule abstraction, not on a concrete rule.
public sealed class Checkout
{
    private readonly IDiscountRule _rule;

    public Checkout(IDiscountRule rule)
    {
        _rule = rule;
    }

    public int Price(IEnumerable<int> lines) => _rule.Apply(new LineTotal().Sum(lines));
}
```

**Expected output**

```text
200
180
order received
```

### DRY

DRY, which stands for "don't repeat yourself," says that each piece of knowledge should have one authoritative place in the code. A rule that appears in two places drifts apart when only one copy changes. This example keeps the tax rate in one static class. The invoice total and the receipt line both read the rate from that class, so changing the rate changes both outputs.

```csharp
var invoice = new Invoice();
var receipt = new Receipt();

Console.WriteLine($"Invoice total: {invoice.Total(250)}");
Console.WriteLine(receipt.Line(250));
Console.WriteLine($"Rate: {Tax.RatePercent}%");

public static class Tax
{
    public const int RatePercent = 20;

    public static int Of(int amount) => amount * RatePercent / 100;
}

public sealed class Invoice
{
    public int Total(int net) => net + Tax.Of(net);
}

public sealed class Receipt
{
    public string Line(int net) => $"Tax: {Tax.Of(net)}";
}
```

**Expected output**

```text
Invoice total: 300
Tax: 50
Rate: 20%
```

### KISS

KISS, which stands for "keep it simple," says the simplest code that meets the requirement is usually the best code. A switch expression with three arms is easier to read than a table of classes or a rule engine for the same job. This example maps a score to a letter grade in one expression. Relational patterns in switch expressions need C# 9 (.NET 5).

```csharp
Console.WriteLine(Grade(95));
Console.WriteLine(Grade(82));
Console.WriteLine(Grade(40));

static string Grade(int score) => score switch
{
    >= 90 => "A",
    >= 80 => "B",
    >= 70 => "C",
    _ => "F",
};
```

**Expected output**

```text
A
B
F
```

### YAGNI

YAGNI, which stands for "you aren't going to need it," says to build only what the current requirements need. A plugin registry, a message queue, or a configuration system added before anyone asks for them adds code to read and test without any benefit. This example implements the one requirement that exists: format a confirmation message. When a second channel is needed, the team adds an interface then.

```csharp
var confirmation = new OrderConfirmation();
Console.WriteLine(confirmation.Message(1042));

public sealed class OrderConfirmation
{
    public string Message(int orderId) => $"Order {orderId} confirmed";
}
```

**Expected output**

```text
Order 1042 confirmed
```

### Dependency inversion

The dependency inversion principle says high-level policy should not depend on low-level details. Both should depend on an abstraction, and the abstraction belongs to the high-level side. An order service decides how to place an order. It depends on an `IPaymentGateway` interface, so a real payment provider or a test fake can implement it. The example uses a fake gateway that prints each charge.

```csharp
var service = new OrderService(new FakeGateway());
Console.WriteLine(service.Place("acct-7", 45));

public interface IPaymentGateway
{
    bool Charge(string account, int amount);
}

public sealed class FakeGateway : IPaymentGateway
{
    public bool Charge(string account, int amount)
    {
        Console.WriteLine($"Charged {account}: {amount}");
        return true;
    }
}

public sealed class OrderService
{
    private readonly IPaymentGateway _gateway;

    public OrderService(IPaymentGateway gateway)
    {
        _gateway = gateway;
    }

    public string Place(string account, int amount) => _gateway.Charge(account, amount) ? "Order placed" : "Payment failed";
}
```

**Expected output**

```text
Charged acct-7: 45
Order placed
```

### Dependency injection

Dependency injection gives a class the objects it needs through its constructor, so the class does not create or look up its own dependencies. A container registers which implementation satisfies each interface and builds the object graph. This example uses `Microsoft.Extensions.DependencyInjection`, which is the container that ASP.NET Core uses. The container resolves `ReportService` and supplies the `PoliteGreeter` that the service needs.

Requires NuGet package `Microsoft.Extensions.DependencyInjection` version 10.0.0.

```csharp
using Microsoft.Extensions.DependencyInjection;

var services = new ServiceCollection();
services.AddSingleton<IGreeter, PoliteGreeter>();
services.AddTransient<ReportService>();

using ServiceProvider provider = services.BuildServiceProvider();
ReportService report = provider.GetRequiredService<ReportService>();
Console.WriteLine(report.Build());

public interface IGreeter
{
    string Greet(string name);
}

public sealed class PoliteGreeter : IGreeter
{
    public string Greet(string name) => $"Good day, {name}.";
}

public sealed class ReportService
{
    private readonly IGreeter _greeter;

    public ReportService(IGreeter greeter)
    {
        _greeter = greeter;
    }

    public string Build() => _greeter.Greet("Ada");
}
```

**Expected output**

```text
Good day, Ada.
```

### Inversion of control

Inversion of control means the framework or the caller controls the flow, and the code you write runs when the framework calls it. A workflow engine owns the loop that runs each step in order, and the application supplies the steps. The application does not write the loop itself. Dependency injection is one form of inversion of control, and the engine below is another.

```csharp
var workflow = new Workflow();
workflow.AddStep(text => text.Trim());
workflow.AddStep(text => text.ToUpperInvariant());
workflow.AddStep(text => $"[{text}]");
Console.WriteLine(workflow.Run("  order  "));

public sealed class Workflow
{
    private readonly List<Func<string, string>> _steps = new();

    public void AddStep(Func<string, string> step) => _steps.Add(step);

    public string Run(string input)
    {
        string current = input;
        foreach (Func<string, string> step in _steps)
        {
            current = step(current);
        }

        return current;
    }
}
```

**Expected output**

```text
[ORDER]
```

### Clean Architecture

Clean Architecture arranges code in layers and enforces one rule: source code dependencies point inward, toward the domain. The domain holds entities and business rules with no dependencies. The application layer holds use cases and defines the interfaces it needs. Infrastructure, such as a database or an API client, implements those interfaces and depends on the inner layers. This example shows the three layers in one file. The use case depends on the `IProductRepository` interface, and the in-memory repository provides the data.

```csharp
var useCase = new GetPriceUseCase(new InMemoryProductRepository());
Console.WriteLine(useCase.Execute("A-100"));
Console.WriteLine(useCase.Execute("Z-999"));

// Domain layer: entity with no dependencies.
public sealed record Product(string Sku, int PriceCents);

// Application layer: the use case owns the interface it needs.
public interface IProductRepository
{
    Product? Find(string sku);
}

public sealed class GetPriceUseCase
{
    private readonly IProductRepository _products;

    public GetPriceUseCase(IProductRepository products)
    {
        _products = products;
    }

    public string Execute(string sku)
    {
        Product? product = _products.Find(sku);
        return product is null ? $"{sku}: not found" : $"{sku}: {product.PriceCents} cents";
    }
}

// Infrastructure layer: implements the application interface.
public sealed class InMemoryProductRepository : IProductRepository
{
    private readonly Dictionary<string, Product> _items = new()
    {
        ["A-100"] = new Product("A-100", 1299),
    };

    public Product? Find(string sku) => _items.GetValueOrDefault(sku);
}
```

**Expected output**

```text
A-100: 1299 cents
Z-999: not found
```

### Hexagonal Architecture

Hexagonal Architecture, also called ports and adapters, places the application core at the center. The core talks to the outside world only through ports, which are interfaces the core defines. Adapters implement the ports for a database, a message bus, a user interface, or a test. Any adapter can replace another without changing the core. This example has an order service with two ports, a store port and a notifier port, and two adapters that print their work.

```csharp
var service = new OrderService(new MemoryOrderStore(), new ConsoleNotifier());
service.Place("ORD-1");

// Ports: interfaces that the core owns.
public interface IOrderStore
{
    void Save(string orderId);
}

public interface INotifier
{
    void Notify(string message);
}

// Core: business flow that depends only on ports.
public sealed class OrderService
{
    private readonly IOrderStore _store;
    private readonly INotifier _notifier;

    public OrderService(IOrderStore store, INotifier notifier)
    {
        _store = store;
        _notifier = notifier;
    }

    public void Place(string orderId)
    {
        _store.Save(orderId);
        _notifier.Notify($"Order {orderId} placed");
    }
}

// Adapters: implementations for one environment.
public sealed class MemoryOrderStore : IOrderStore
{
    private readonly List<string> _saved = new();

    public void Save(string orderId)
    {
        _saved.Add(orderId);
        Console.WriteLine($"Saved {orderId} ({_saved.Count} total)");
    }
}

public sealed class ConsoleNotifier : INotifier
{
    public void Notify(string message) => Console.WriteLine($"Notify: {message}");
}
```

**Expected output**

```text
Saved ORD-1 (1 total)
Notify: Order ORD-1 placed
```

### Onion Architecture

Onion Architecture draws the same inward dependency rule as Clean Architecture, with the domain model at the center. Domain services and interfaces sit in the next ring, application services in the ring after that, and infrastructure in the outer ring. Each ring depends only on the rings inside it. This example keeps the `Account` rule in the center, the withdrawal service in the application ring, and a fake repository in the outer ring.

```csharp
var service = new WithdrawalService(new FakeAccountRepository());
Console.WriteLine(service.Withdraw("Ada", 30));
Console.WriteLine(service.Withdraw("Ada", 500));

// Domain center: the account rule.
public sealed class Account
{
    public Account(string owner, int balance)
    {
        Owner = owner;
        Balance = balance;
    }

    public string Owner { get; }

    public int Balance { get; private set; }

    public void Withdraw(int amount)
    {
        if (amount > Balance)
        {
            throw new InvalidOperationException("Insufficient funds");
        }

        Balance -= amount;
    }
}

// Domain interface, implemented by the outer ring.
public interface IAccountRepository
{
    Account Get(string owner);
}

// Application ring: uses the domain, not the infrastructure.
public sealed class WithdrawalService
{
    private readonly IAccountRepository _accounts;

    public WithdrawalService(IAccountRepository accounts)
    {
        _accounts = accounts;
    }

    public string Withdraw(string owner, int amount)
    {
        Account account = _accounts.Get(owner);
        try
        {
            account.Withdraw(amount);
            return $"{owner} balance: {account.Balance}";
        }
        catch (InvalidOperationException ex)
        {
            return $"{owner} rejected: {ex.Message}";
        }
    }
}

// Outer ring: infrastructure implementation.
public sealed class FakeAccountRepository : IAccountRepository
{
    private readonly Account _account = new("Ada", 100);

    public Account Get(string owner) => _account;
}
```

**Expected output**

```text
Ada balance: 70
Ada rejected: Insufficient funds
```

### Domain-Driven Design

Domain-Driven Design (DDD) models the business with the vocabulary of the domain. An aggregate is a cluster of objects that changes together, and its root is the only entry point for changes. A value object has no identity and compares by its values. The `Order` root protects its rules: it rejects a line with a quantity of zero, and it computes its total from its lines. The `Money` value object is a `record struct`, which needs C# 10 (.NET 6).

```csharp
var order = new Order("ORD-42");
order.AddLine("PEN", Money.Of(150), 2);
order.AddLine("PAD", Money.Of(400), 1);

Console.WriteLine($"Lines: {order.Lines.Count}");
Console.WriteLine($"Total cents: {order.Total.Cents}");

try
{
    order.AddLine("BAD", Money.Of(100), 0);
}
catch (ArgumentException ex)
{
    Console.WriteLine($"Rejected: {ex.ParamName}");
}

public readonly record struct Money(int Cents)
{
    public static Money Of(int cents) => cents < 0 ? throw new ArgumentOutOfRangeException(nameof(cents)) : new Money(cents);

    public Money Add(Money other) => new(Cents + other.Cents);
}

public sealed class OrderLine
{
    public OrderLine(string sku, Money unitPrice, int quantity)
    {
        Sku = sku;
        UnitPrice = unitPrice;
        Quantity = quantity;
    }

    public string Sku { get; }

    public Money UnitPrice { get; }

    public int Quantity { get; }

    public Money Total => Money.Of(UnitPrice.Cents * Quantity);
}

public sealed class Order
{
    private readonly List<OrderLine> _lines = new();

    public Order(string id)
    {
        Id = id;
    }

    public string Id { get; }

    public IReadOnlyList<OrderLine> Lines => _lines;

    public Money Total => _lines.Aggregate(Money.Of(0), (sum, line) => sum.Add(line.Total));

    public void AddLine(string sku, Money unitPrice, int quantity)
    {
        if (quantity <= 0)
        {
            throw new ArgumentException("Quantity must be positive", nameof(quantity));
        }

        _lines.Add(new OrderLine(sku, unitPrice, quantity));
    }
}
```

**Expected output**

```text
Lines: 2
Total cents: 700
Rejected: quantity
```

### CQRS

Command Query Responsibility Segregation (CQRS) separates the write path from the read path. Commands change state and return little. Queries read a model shaped for the screen or report that needs the data. The two sides can use different storage and different models, and the read model updates from the commands it receives. This example accepts three orders through a write model, projects each one into a read model, and queries the totals from the read model.

```csharp
var write = new OrderWriteModel();
var read = new OrderReadModel();
PlaceOrderCommand[] commands = { new("PEN", 2), new("PEN", 3), new("PAD", 1) };

foreach (PlaceOrderCommand command in commands)
{
    int position = write.Handle(command);
    read.Project(command);
    Console.WriteLine($"Accepted order {position}");
}

Console.WriteLine($"PEN quantity: {read.QuantityFor("PEN")}");

public sealed record PlaceOrderCommand(string Sku, int Quantity);

public sealed class OrderWriteModel
{
    private readonly List<PlaceOrderCommand> _log = new();

    public int Handle(PlaceOrderCommand command)
    {
        _log.Add(command);
        return _log.Count;
    }
}

public sealed class OrderReadModel
{
    private readonly Dictionary<string, int> _totals = new();

    public void Project(PlaceOrderCommand command)
    {
        _totals[command.Sku] = _totals.GetValueOrDefault(command.Sku) + command.Quantity;
    }

    public int QuantityFor(string sku) => _totals.GetValueOrDefault(sku);
}
```

**Expected output**

```text
Accepted order 1
Accepted order 2
Accepted order 3
PEN quantity: 5
```

### Event Sourcing

Event Sourcing stores each change as an event in an append-only log. The current state is not stored directly. It is rebuilt by applying the events in order, so the log holds the full history. This example records deposits and withdrawals as events, computes the balance from them, and rebuilds the same balance from the stored event list. The `switch` expression in `Apply` maps each event type to its effect on the balance.

```csharp
var account = new EventSourcedAccount();
account.Deposit(100);
account.Withdraw(30);
account.Deposit(5);

Console.WriteLine($"Balance: {account.Balance}");
Console.WriteLine($"Events stored: {account.Events.Count}");

EventSourcedAccount restored = EventSourcedAccount.Replay(account.Events);
Console.WriteLine($"Restored balance: {restored.Balance}");

public abstract record AccountEvent;

public sealed record Deposited(int Amount) : AccountEvent;

public sealed record Withdrawn(int Amount) : AccountEvent;

public sealed class EventSourcedAccount
{
    private readonly List<AccountEvent> _events = new();

    public int Balance { get; private set; }

    public IReadOnlyList<AccountEvent> Events => _events;

    public void Deposit(int amount) => Record(new Deposited(amount));

    public void Withdraw(int amount)
    {
        if (amount > Balance)
        {
            throw new InvalidOperationException("Insufficient funds");
        }

        Record(new Withdrawn(amount));
    }

    public static EventSourcedAccount Replay(IEnumerable<AccountEvent> history)
    {
        var account = new EventSourcedAccount();
        foreach (AccountEvent change in history)
        {
            account.Apply(change);
            account._events.Add(change);
        }

        return account;
    }

    private void Record(AccountEvent change)
    {
        Apply(change);
        _events.Add(change);
    }

    private void Apply(AccountEvent change)
    {
        Balance = change switch
        {
            Deposited deposited => Balance + deposited.Amount,
            Withdrawn withdrawn => Balance - withdrawn.Amount,
            _ => Balance,
        };
    }
}
```

**Expected output**

```text
Balance: 75
Events stored: 3
Restored balance: 75
```

## Common pitfalls

- Adding a pattern before a second variation exists. The code gains interfaces and classes that no one needs, and each change touches more files. Write the direct code first, and introduce the pattern when a second case appears.
- Using a singleton for mutable shared state. Tests that change the instance affect later tests, so results depend on test order. Register the object with a DI container, or pass it through a constructor, so each test creates its own copy.
- Calling `new` for a dependency inside a class. The class hides what it needs, and tests cannot replace the dependency. Take the dependency as a constructor parameter of an interface type.
- Making a decorator or proxy with a different interface than the wrapped object. Callers that expect the original interface fail to compile or skip the added behavior. Implement the same interface on the wrapper.
- Stacking decorators in an order that changes the result. A logging decorator outside a retry decorator logs once per call, and inside it logs every attempt. Decide the order on purpose and document it.
- Subscribing observers without unsubscribing them. The subject keeps the observers alive, so memory grows and stale handlers still run. Remove the observer when it is no longer needed, or implement `IDisposable` on the subscription.
- Putting every rule into one mediator. The mediator becomes a large class that all changes touch. Keep each mediator focused on one interaction group.
- Overriding every step in a template method. The base class no longer controls the algorithm, and subclasses do the work that the base should do. Keep the fixed steps in the base class and make only the true variation points virtual or abstract.
- Writing a Clean Architecture project where the domain refers to a database or web type. Changes to the database cascade into business rules. Check the project references, and keep the `Microsoft.EntityFrameworkCore` and `Microsoft.AspNetCore` references out of the domain project.
- Modeling an aggregate with public setters on every property. Any caller can break an invariant without going through the root. Expose behavior methods such as `AddLine`, and make the properties read-only.
- Splitting reads and writes with CQRS for a small CRUD screen. The project gets two models and a synchronization step for no benefit. Use CQRS only where read and write needs differ enough to justify it.
- Changing an event's meaning after events are stored. Replaying old events produces a different balance, or the replay throws. Add a new event type for the new meaning, and version the event shape before changing stored data.
- Treating DRY as a reason to merge unrelated code. Two rules that look alike today can change for different reasons, and a shared method then couples them. Share code when the two copies represent one piece of knowledge.

## Mastery challenge

Design an extensible e-commerce system using Clean Architecture and DDD.
