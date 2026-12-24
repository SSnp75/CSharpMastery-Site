# Object-Oriented Programming

## Concept

Object-oriented programming (OOP) models a program as objects that hold state and expose behavior. A class is the blueprint for those objects. Each `new` expression creates an object, which is an instance of the class. A class is a reference type, so a variable holds a reference to the object, and two variables can refer to the same object.

Four ideas carry most of the design. Encapsulation hides state behind members that check and control changes. Abstraction exposes only the contract a caller needs. Inheritance lets a derived class reuse and specialize a base class. Polymorphism lets code call the correct override through a base type. An interface defines a contract with no state, and a struct or record defines a value-based type.

Good designs favor composition, where one object holds another, over deep inheritance trees. The SOLID principles give rules for keeping each class focused, replaceable, and easy to test.

## Syntax

```text
<access-modifier> class <class-name> : <base-class>, <interface-name>
{
    <access-modifier> <class-name>(<parameter-list>) : this(<arguments>)
    {
    }

    <access-modifier> <return-type> <member-name> { get; set; }
}
```

Angle brackets mark parts you replace. A class can have one base class and any number of interfaces, and the base class comes first in the list. A constructor can call another constructor of the same class with `this(...)`, or a base constructor with `base(...)`. Examples on this page use top-level statements, which need C# 9 (.NET 5) or later. The `: this(...)` and `: base(...)` forms are the same in every C# version.

## Use cases

### Classes and objects

A class declares fields, properties, and methods that every instance shares. Each object has its own copy of instance state, such as the balance in an account. This program creates two accounts, deposits into one, and compares the two object references.

```csharp
var first = new Account("Ada");
first.Deposit(50);

var second = new Account("Lin");

Console.WriteLine($"{first.Owner}: {first.Balance}");
Console.WriteLine($"{second.Owner}: {second.Balance}");
Console.WriteLine($"Same object: {ReferenceEquals(first, second)}");

public class Account
{
    public Account(string owner)
    {
        Owner = owner;
    }

    public string Owner { get; }
    public int Balance { get; private set; }

    public void Deposit(int amount)
    {
        Balance += amount;
    }
}
```

**Expected output**

```text
Ada: 50
Lin: 0
Same object: False
```

### Constructors

A constructor runs when `new` creates an object, and it sets the initial state. A constructor has the same name as its class and no return type. This `Rectangle` class requires a width and a height, so no caller can create a rectangle with missing values.

```csharp
var box = new Rectangle(3, 4);
Console.WriteLine($"Area of {box.Width}x{box.Height}: {box.Area}");

public class Rectangle
{
    public Rectangle(int width, int height)
    {
        Width = width;
        Height = height;
    }

    public int Width { get; }
    public int Height { get; }
    public int Area => Width * Height;
}
```

**Expected output**

```text
Area of 3x4: 12
```

### Constructor chaining

Constructor chaining lets one constructor call another. `: this(...)` calls another constructor in the same class, and `: base(...)` calls a constructor in the base class. The base constructor always runs before the body of the derived constructor. In this example, `new Square(4)` runs the private constructor through `this(...)`, which calls `Shape` through `base(...)`.

```csharp
var square = new Square(4);
Console.WriteLine($"{square.Name} with side {square.Side}");

public class Shape
{
    public Shape(string name)
    {
        Name = name;
        Console.WriteLine($"Shape constructor ran for {name}");
    }

    public string Name { get; }
}

public class Square : Shape
{
    public Square(int side) : this(side, "Square")
    {
    }

    private Square(int side, string label) : base(label)
    {
        Side = side;
        Console.WriteLine($"Square constructor ran with side {side}");
    }

    public int Side { get; }
}
```

**Expected output**

```text
Shape constructor ran for Square
Square constructor ran with side 4
Square with side 4
```

### Static constructors

A static constructor sets up static state. The runtime calls it once, before the first instance is created or the first static member is used. It takes no access modifier and no parameters. This program prints a line before it creates the first `Counter`, so the output shows when the static constructor runs.

```csharp
Console.WriteLine("Before first Counter");
new Counter();
new Counter();
Console.WriteLine($"Counter.Created: {Counter.Created}");

public class Counter
{
    public static int Created;

    static Counter()
    {
        Console.WriteLine("Static constructor ran once");
    }

    public Counter()
    {
        Created++;
    }
}
```

**Expected output**

```text
Before first Counter
Static constructor ran once
Counter.Created: 2
```

### Encapsulation

Encapsulation keeps state private and changes it through members that enforce rules. The `Thermostat` class stores its target in a private field, and `SetTarget` rejects values below absolute zero. A caller cannot store an invalid value because the field is private.

```csharp
var thermostat = new Thermostat();
thermostat.SetTarget(21);
Console.WriteLine($"Target: {thermostat.Target}");

try
{
    thermostat.SetTarget(-500);
}
catch (ArgumentOutOfRangeException ex)
{
    Console.WriteLine($"Rejected parameter: {ex.ParamName}");
}

Console.WriteLine($"Target after rejection: {thermostat.Target}");

public class Thermostat
{
    private int _target;

    public int Target => _target;

    public void SetTarget(int celsius)
    {
        if (celsius < -273)
        {
            throw new ArgumentOutOfRangeException(nameof(celsius), "Temperature is below absolute zero.");
        }

        _target = celsius;
    }
}
```

**Expected output**

```text
Target: 21
Rejected parameter: celsius
Target after rejection: 21
```

### Abstraction

Abstraction gives callers a small set of members and hides how they work. An `abstract` class can declare members that derived classes must implement, and it cannot be instantiated. The `Report` class below exposes `Publish` and keeps the formatting private, while each derived class decides where the text goes.

```csharp
var reporter = new ConsoleReport();
reporter.Publish("Build finished");

public abstract class Report
{
    public void Publish(string message)
    {
        string text = Format(message);
        Write(text);
    }

    private static string Format(string message) => $"[report] {message}";

    protected abstract void Write(string text);
}

public class ConsoleReport : Report
{
    protected override void Write(string text)
    {
        Console.WriteLine(text);
    }
}
```

**Expected output**

```text
[report] Build finished
```

### Inheritance

Inheritance lets a derived class reuse the members of its base class and add its own members. The `Dog` class inherits `Describe` from `Animal` and adds `Fetch`. A `Dog` is also an `Animal`, so the `is` operator returns `True`.

```csharp
var dog = new Dog("Rex");
Console.WriteLine(dog.Describe());
Console.WriteLine(dog.Fetch());
Console.WriteLine($"Dog is an Animal: {dog is Animal}");

public class Animal
{
    public Animal(string name)
    {
        Name = name;
    }

    public string Name { get; }

    public string Describe() => $"{Name} is an animal.";
}

public class Dog : Animal
{
    public Dog(string name) : base(name)
    {
    }

    public string Fetch() => $"{Name} fetches the ball.";
}
```

**Expected output**

```text
Rex is an animal.
Rex fetches the ball.
Dog is an Animal: True
```

### Polymorphism

Polymorphism lets code call a method through a base type and run the override that belongs to the actual object. The `zoo` array holds an `Animal` reference for each element, and the loop calls `Speak` without knowing the concrete type. The array uses a collection expression, which needs C# 12 (.NET 8).

```csharp
Animal[] zoo = [new Dog("Rex"), new Cat("Tom")];

foreach (Animal animal in zoo)
{
    Console.WriteLine($"{animal.Name} says {animal.Speak()}");
}

public class Animal
{
    public Animal(string name)
    {
        Name = name;
    }

    public string Name { get; }

    public virtual string Speak() => "...";
}

public class Dog : Animal
{
    public Dog(string name) : base(name)
    {
    }

    public override string Speak() => "Woof";
}

public class Cat : Animal
{
    public Cat(string name) : base(name)
    {
    }

    public override string Speak() => "Meow";
}
```

**Expected output**

```text
Rex says Woof
Tom says Meow
```

### Method overloading and overriding

Overloading declares several methods with the same name and different parameter lists. The compiler picks the overload from the argument types. Overriding replaces a base class's `virtual` method in a derived class with the `override` keyword. This program calls three overloads of `Print` and one overridden `Label` method.

```csharp
var printer = new Printer();
Console.WriteLine(printer.Print(5));
Console.WriteLine(printer.Print("hi"));
Console.WriteLine(printer.Print(2, 3));

Labeler labeler = new FancyLabeler();
Console.WriteLine(labeler.Label("Box"));

public class Printer
{
    public string Print(int value) => $"int: {value}";

    public string Print(string value) => $"string: {value}";

    public string Print(int first, int second) => $"pair: {first}, {second}";
}

public class Labeler
{
    public virtual string Label(string text) => text;
}

public class FancyLabeler : Labeler
{
    public override string Label(string text) => $"*** {text} ***";
}
```

**Expected output**

```text
int: 5
string: hi
pair: 2, 3
*** Box ***
```

### Virtual and abstract methods

A `virtual` method has a default implementation that a derived class may replace. An `abstract` method has no body, and every non-abstract derived class must override it. The `Employee` class declares `MonthlyPay` as abstract and `Title` as virtual, so `Intern` keeps the default title.

```csharp
Employee[] staff = [new Manager(), new Intern()];

foreach (Employee person in staff)
{
    Console.WriteLine($"{person.Title()} earns {person.MonthlyPay()} per month");
}

public abstract class Employee
{
    public abstract int MonthlyPay();

    public virtual string Title() => "Employee";
}

public class Manager : Employee
{
    public override int MonthlyPay() => 5000;

    public override string Title() => "Manager";
}

public class Intern : Employee
{
    public override int MonthlyPay() => 1200;
}
```

**Expected output**

```text
Manager earns 5000 per month
Employee earns 1200 per month
```

### Interfaces

An interface declares members that a class must implement, and it holds no instance state. A class can implement many interfaces. The `IStore` interface below is used as the variable type, so the caller does not depend on `MemoryStore`. Target-typed `new`, used in the field initializer, needs C# 9 (.NET 5).

```csharp
IStore store = new MemoryStore();
store.Save("first");
store.Save("second");
Console.WriteLine($"Saved {store.Count} items");

public interface IStore
{
    void Save(string item);

    int Count { get; }
}

public class MemoryStore : IStore
{
    private readonly List<string> _items = new();

    public int Count => _items.Count;

    public void Save(string item)
    {
        _items.Add(item);
    }
}
```

**Expected output**

```text
Saved 2 items
```

### Explicit interface implementation

Explicit interface implementation writes a member with its interface name, such as `string IFrench.Greet()`. The member is then available only through a variable of that interface type. This lets one class implement two interfaces that both declare `Greet` with different behavior.

```csharp
Greeter greeter = new Greeter();
IFrench french = greeter;
IEnglish english = greeter;

Console.WriteLine(french.Greet());
Console.WriteLine(english.Greet());

public interface IFrench
{
    string Greet();
}

public interface IEnglish
{
    string Greet();
}

public class Greeter : IFrench, IEnglish
{
    string IFrench.Greet() => "Bonjour";

    string IEnglish.Greet() => "Hello";
}
```

**Expected output**

```text
Bonjour
Hello
```

### Sealed classes

A `sealed` class cannot be used as a base class. A `sealed` override stops a derived class further down the chain from overriding the same method again. This program checks the `IsSealed` flag of each type with reflection, and it calls the sealed override on `Car`.

```csharp
Console.WriteLine($"Token is sealed: {typeof(Token).IsSealed}");
Console.WriteLine($"Vehicle is sealed: {typeof(Vehicle).IsSealed}");
Console.WriteLine($"string is sealed: {typeof(string).IsSealed}");

var car = new Car();
Console.WriteLine(car.Wheels());

public sealed class Token
{
    public string Value { get; init; } = "";
}

public class Vehicle
{
    public virtual int Wheels() => 0;
}

public class Car : Vehicle
{
    public sealed override int Wheels() => 4;
}
```

**Expected output**

```text
Token is sealed: True
Vehicle is sealed: False
string is sealed: True
4
```

### Partial classes

The `partial` modifier lets one class be declared in several parts. The compiler joins the parts into one class with the same name in the same namespace. Tools often split a class across files, and generated code uses this feature. This example declares `Report` in two parts in one file to show the join.

```csharp
var report = new Report();
Console.WriteLine($"{report.Title()} | {report.Footer()}");

public partial class Report
{
    public string Title() => "Sales";
}

public partial class Report
{
    public string Footer() => "Confidential";
}
```

**Expected output**

```text
Sales | Confidential
```

### Properties and indexers

A property exposes a value through `get` and `set` accessors, and its backing storage stays hidden. An indexer, declared as `this[int index]`, lets callers read and write an element with square brackets. The `ScoreBoard` class uses a property for the count and a computed property for the total.

```csharp
var scores = new ScoreBoard(3);
scores[0] = 20;
scores[1] = 35;

Console.WriteLine($"Count: {scores.Count}");
Console.WriteLine($"Item 1: {scores[1]}");
Console.WriteLine($"Total: {scores.Total}");

public class ScoreBoard
{
    private readonly int[] _values;

    public ScoreBoard(int size)
    {
        _values = new int[size];
    }

    public int Count => _values.Length;

    public int Total
    {
        get
        {
            int sum = 0;
            foreach (int value in _values)
            {
                sum += value;
            }

            return sum;
        }
    }

    public int this[int index]
    {
        get => _values[index];
        set => _values[index] = value;
    }
}
```

**Expected output**

```text
Count: 3
Item 1: 35
Total: 55
```

### Records

A record is a reference type whose compiler-generated members compare the values of its properties. A positional record declares its properties in the primary constructor parameter list. The `with` expression copies a record and changes selected properties. Records need C# 9 (.NET 5).

```csharp
var original = new Person("Ada", "Lovelace");
var same = new Person("Ada", "Lovelace");
var renamed = original with { LastName = "King" };

Console.WriteLine($"original == same: {original == same}");
Console.WriteLine($"original == renamed: {original == renamed}");
Console.WriteLine($"renamed: {renamed}");

public record Person(string FirstName, string LastName);
```

**Expected output**

```text
original == same: True
original == renamed: False
renamed: Person { FirstName = Ada, LastName = King }
```

### Structs

A struct is a value type. Assigning a struct copies the whole value, and a `default` struct has every field set to its zero value. This `Vector2D` struct is copied when assigned, so the change to the copy leaves the original unchanged.

```csharp
Vector2D first = new Vector2D(3, 4);
Vector2D copy = first;
copy.X = 10;

Console.WriteLine($"first.X = {first.X}, copy.X = {copy.X}");
Console.WriteLine($"Default sum = {default(Vector2D).Sum}");

public struct Vector2D
{
    public Vector2D(int x, int y)
    {
        X = x;
        Y = y;
    }

    public int X { get; set; }
    public int Y { get; set; }
    public int Sum => X + Y;
}
```

**Expected output**

```text
first.X = 3, copy.X = 10
Default sum = 0
```

### Composition vs. inheritance

Composition builds a class from objects it holds, and inheritance builds a class from a base class it is. The `Car` class below holds an `IPowerSource` and asks it to start, so the car works with any power source without inheriting from one. A new power source needs no change to `Car`.

```csharp
var electric = new Car(new ElectricMotor());
var petrol = new Car(new PetrolEngine());

Console.WriteLine(electric.Drive());
Console.WriteLine(petrol.Drive());

public interface IPowerSource
{
    string Start();
}

public class ElectricMotor : IPowerSource
{
    public string Start() => "Electric motor started";
}

public class PetrolEngine : IPowerSource
{
    public string Start() => "Petrol engine started";
}

public class Car
{
    private readonly IPowerSource _power;

    public Car(IPowerSource power)
    {
        _power = power;
    }

    public string Drive() => $"{_power.Start()}, car moving";
}
```

**Expected output**

```text
Electric motor started, car moving
Petrol engine started, car moving
```

### Object equality and identity

Identity asks whether two variables refer to the same object, and `ReferenceEquals` tests that. Equality asks whether two objects have equal values. By default, `Equals` on a class tests identity. Overriding `Equals` and `GetHashCode` gives value equality, which a `HashSet<T>` requires to treat equal objects as one element.

```csharp
var plainA = new PlainKey("A-1");
var plainB = new PlainKey("A-1");

var valueA = new ValueKey("A-1");
var valueB = new ValueKey("A-1");

Console.WriteLine($"Plain equal: {plainA.Equals(plainB)}");
Console.WriteLine($"Value equal: {valueA.Equals(valueB)}");
Console.WriteLine($"Same reference: {ReferenceEquals(valueA, valueB)}");

var keys = new HashSet<ValueKey> { valueA, valueB };
Console.WriteLine($"Set count: {keys.Count}");

public class PlainKey
{
    public PlainKey(string code)
    {
        Code = code;
    }

    public string Code { get; }
}

public class ValueKey
{
    public ValueKey(string code)
    {
        Code = code;
    }

    public string Code { get; }

    public override bool Equals(object? obj)
    {
        return obj is ValueKey other && other.Code == Code;
    }

    public override int GetHashCode()
    {
        return Code.GetHashCode();
    }
}
```

**Expected output**

```text
Plain equal: False
Value equal: True
Same reference: False
Set count: 1
```

### SOLID principles

The SOLID principles are five rules for class design: single responsibility, open/closed, Liskov substitution, interface segregation, and dependency inversion. This program applies three of them. `Checkout` computes a total and nothing else (single responsibility). New discount rules are added as new classes without editing `Checkout` (open/closed). `Checkout` depends on the `IDiscountPolicy` abstraction, not on a concrete discount (dependency inversion).

```csharp
var fullPrice = new Checkout(new NoDiscount());
var saleCheckout = new Checkout(new TenPercentOff());

Console.WriteLine($"Full price total: {fullPrice.Total(10000)}");
Console.WriteLine($"Sale total: {saleCheckout.Total(10000)}");

public interface IDiscountPolicy
{
    int Apply(int amountCents);
}

public sealed class NoDiscount : IDiscountPolicy
{
    public int Apply(int amountCents) => amountCents;
}

public sealed class TenPercentOff : IDiscountPolicy
{
    public int Apply(int amountCents) => amountCents - amountCents / 10;
}

public sealed class Checkout
{
    private readonly IDiscountPolicy _policy;

    public Checkout(IDiscountPolicy policy)
    {
        _policy = policy;
    }

    public int Total(int amountCents) => _policy.Apply(amountCents);
}
```

**Expected output**

```text
Full price total: 10000
Sale total: 9000
```

## Common pitfalls

- Using `==` on two class instances and expecting their fields to be compared. The result is `False` for two separate objects, because `==` compares references unless the type overloads it. Override `Equals` and `GetHashCode`, or use a record for value equality.
- Calling a virtual method from a constructor. The derived override runs before the derived constructor sets its fields, so the override reads default or `null` values. Move the call out of the constructor, or make the method non-virtual.
- Writing a method with the same signature as a base method and omitting `override`. The compiler reports warning CS0114, and a call through a base-type variable runs the base method. Add `override` to replace the base method, or `new` only when hiding is intended.
- Changing a property of a struct that is returned from a property or indexer. The change applies to a temporary copy, so the stored value stays the same. Assign a new struct value back, or use a class when the object must change in place.
- Using a mutable class as a key in a `HashSet<T>` or `Dictionary<TKey,TValue>`, then changing the key. The collection stops finding the item because its hash code changed. Use keys that do not change after insertion.
- Calling an explicitly implemented interface member through the class type, as in `greeter.Greet()`. The compiler reports error CS1061. Cast the object to the interface type first.
- Deriving a class from another class only to reuse a few methods. The derived class inherits every public member, including ones that do not fit. Hold the needed object as a field instead, which is composition.
- Omitting a `base(...)` call when the base class has no parameterless constructor. The compiler reports error CS1501 on the derived constructor. Pass the required arguments with `: base(...)`.
- Declaring a `record` with a `List<T>` property and expecting equal lists to make records equal. Record equality compares the list references, so two records with equal contents are not equal. Use an immutable collection type, or override `Equals`.
- Throwing an exception from a static constructor. The runtime wraps the error in `TypeInitializationException` and the type cannot be used again in that process. Keep static constructors simple, and move work that can fail into a method called by the caller.

## Mastery challenge

Design a modular banking application using SOLID principles.
