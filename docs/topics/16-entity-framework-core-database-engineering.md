# Entity Framework Core and Database Engineering

## Concept

Entity Framework Core (EF Core) is the object-relational mapper (ORM) for .NET. It maps classes to tables, translates LINQ queries to SQL, and writes changes back to the database. The entry point is a class that derives from `DbContext`. Each `DbSet<TEntity>` property on that class represents one table. A `DbContext` holds the model, the connection, and the change tracker, so it is a unit of work with a short lifetime. It is not thread-safe, so create one for each request or unit of work and dispose it when the work ends.

EF Core tracks the entities that a context loads or adds. Calling `SaveChanges` turns the tracked changes into `INSERT`, `UPDATE`, and `DELETE` statements and runs them in one transaction. A query runs when the results are enumerated, which is deferred execution. Navigation properties connect related entities, and the loading strategies (eager, lazy, and explicit) decide when related rows are read. `ToQueryString` shows the SQL that a query produces without running it.

Database engineering decides how much work the database does and how many round trips the application makes. Indexes, normalized tables, and clear transaction boundaries control correctness and speed. Concurrency tokens catch two writers that change the same row. Raw SQL covers queries that LINQ cannot express well.

The examples on this page use SQLite through `Microsoft.Data.Sqlite`, so each program runs without a database server. Each example keeps its connection open while the contexts use it, because an in-memory SQLite database exists only while its connection is open. The SQL text differs between database providers, but the EF Core APIs are the same.

## Syntax

```text
var context = new <context-type>(<options>);
context.<dbset-property>.Add(<entity>);
context.SaveChanges();
var <result> = context.<dbset-property>.Where(<predicate>).<terminal-operator>();
```

The `<context-type>` class derives from `DbContext`, and its constructor receives `DbContextOptions<TContext>`. A `DbSet` property returns a query until a terminal operator such as `ToList`, `Single`, or `Count` runs it. `Add` only marks the entity as added, and `SaveChanges` sends the statements to the database. A `DbContext` is disposed when its `using` scope ends, and it should not be used after that.

## Use cases

### ORM architecture

EF Core builds a model from the entity classes and the configuration on the context. `Model` exposes that model at run time. `FindEntityType` returns metadata for one class, and `GetTableName` returns the table that the class maps to. This example reads the metadata without opening a connection.

Requires NuGet packages `Microsoft.EntityFrameworkCore.Sqlite` version 10.0.7 and `SQLitePCLRaw.lib.e_sqlite3` version 2.1.14.
```csharp
using Microsoft.EntityFrameworkCore;

using var db = new ShopContext();
var productType = db.Model.FindEntityType(typeof(Product))!;

Console.WriteLine($"Entity: {productType.ClrType.Name}");
Console.WriteLine($"Table: {productType.GetTableName()}");
Console.WriteLine($"Key property: {productType.FindPrimaryKey()!.Properties[0].Name}");

public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
}

public class ShopContext : DbContext
{
    public DbSet<Product> Products => Set<Product>();

    protected override void OnConfiguring(DbContextOptionsBuilder options) =>
        options.UseSqlite("DataSource=:memory:");
}
```

**Expected output**

```text
Entity: Product
Table: Products
Key property: Id
```

### `DbContext` lifecycle

A `DbContext` is created for one unit of work and disposed when that work ends. Disposing the context releases its connection and makes later use fail. This example adds a product, saves it, disposes the context, and then tries to query the disposed context. The shared connection stays open for the whole program, so the in-memory database survives the context.

Requires NuGet packages `Microsoft.EntityFrameworkCore.Sqlite` version 10.0.7 and `SQLitePCLRaw.lib.e_sqlite3` version 2.1.14.
```csharp
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;

using var connection = new SqliteConnection("DataSource=:memory:");
connection.Open();
var options = new DbContextOptionsBuilder<ShopContext>().UseSqlite(connection).Options;

using (var setup = new ShopContext(options))
{
    setup.Database.EnsureCreated();
}

var context = new ShopContext(options);
context.Products.Add(new Product { Name = "Tea", Price = 4 });
context.SaveChanges();
Console.WriteLine($"Saved products: {context.Products.Count()}");
context.Dispose();

try
{
    _ = context.Products.Count();
}
catch (ObjectDisposedException ex)
{
    Console.WriteLine($"After Dispose: {ex.GetType().Name}");
}

public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
}

public class ShopContext(DbContextOptions<ShopContext> options) : DbContext(options)
{
    public DbSet<Product> Products => Set<Product>();
}
```

**Expected output**

```text
Saved products: 1
After Dispose: ObjectDisposedException
```

### Change tracking

The change tracker records the state of every entity that a context knows about. An entity starts as `Added` after `Add`, becomes `Unchanged` after `SaveChanges`, and becomes `Modified` after a property changes. `Entry` returns the tracking information for one entity. `SaveChanges` writes only the changed columns of modified entities.

Requires NuGet packages `Microsoft.EntityFrameworkCore.Sqlite` version 10.0.7 and `SQLitePCLRaw.lib.e_sqlite3` version 2.1.14.
```csharp
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;

using var connection = new SqliteConnection("DataSource=:memory:");
connection.Open();
var options = new DbContextOptionsBuilder<ShopContext>().UseSqlite(connection).Options;

using var context = new ShopContext(options);
context.Database.EnsureCreated();

var product = new Product { Name = "Tea", Price = 4 };
context.Products.Add(product);
Console.WriteLine($"After Add: {context.Entry(product).State}");

context.SaveChanges();
Console.WriteLine($"After SaveChanges: {context.Entry(product).State}");

product.Price = 5;
Console.WriteLine($"After edit: {context.Entry(product).State}");
Console.WriteLine($"Price modified: {context.Entry(product).Property(p => p.Price).IsModified}");

public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
}

public class ShopContext(DbContextOptions<ShopContext> options) : DbContext(options)
{
    public DbSet<Product> Products => Set<Product>();
}
```

**Expected output**

```text
After Add: Added
After SaveChanges: Unchanged
After edit: Modified
Price modified: True
```

### Entity relationships

A relationship links two entity types through a foreign key. Here a `Blog` has many `Post` rows. The `Post` class holds the `BlogId` foreign key and a `Blog` navigation property. EF Core finds the relationship by convention from these names. The second context reads the blog and its posts with `Include`, which loads the related rows in the same query.

Requires NuGet packages `Microsoft.EntityFrameworkCore.Sqlite` version 10.0.7 and `SQLitePCLRaw.lib.e_sqlite3` version 2.1.14.
```csharp
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;

using var connection = new SqliteConnection("DataSource=:memory:");
connection.Open();
var options = new DbContextOptionsBuilder<BlogContext>().UseSqlite(connection).Options;

using (var writer = new BlogContext(options))
{
    writer.Database.EnsureCreated();
    var blog = new Blog { Title = "Tech" };
    blog.Posts.Add(new Post { Title = "Generics" });
    blog.Posts.Add(new Post { Title = "LINQ" });
    writer.Blogs.Add(blog);
    writer.SaveChanges();
}

using var reader = new BlogContext(options);
var loaded = reader.Blogs.Include(b => b.Posts).Single();
Console.WriteLine($"Blog {loaded.Title} has {loaded.Posts.Count} posts");
foreach (var post in loaded.Posts.OrderBy(p => p.Title))
{
    Console.WriteLine(post.Title);
}

public class Blog
{
    public int Id { get; set; }
    public string Title { get; set; } = string.Empty;
    public List<Post> Posts { get; } = new();
}

public class Post
{
    public int Id { get; set; }
    public string Title { get; set; } = string.Empty;
    public int BlogId { get; set; }
    public Blog? Blog { get; set; }
}

public class BlogContext(DbContextOptions<BlogContext> options) : DbContext(options)
{
    public DbSet<Blog> Blogs => Set<Blog>();
    public DbSet<Post> Posts => Set<Post>();
}
```

**Expected output**

```text
Blog Tech has 2 posts
Generics
LINQ
```

### Fluent API

The fluent API configures the model in `OnModelCreating`. It sets details that conventions cannot infer, such as the table name, the maximum length, the required flag, and a unique index. The example reads that configuration back from the model. Fluent configuration takes precedence over data annotations when both apply to the same property.

Requires NuGet packages `Microsoft.EntityFrameworkCore.Sqlite` version 10.0.7 and `SQLitePCLRaw.lib.e_sqlite3` version 2.1.14.
```csharp
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Metadata;

using var db = new ShopContext();
IEntityType entity = db.Model.FindEntityType(typeof(Product))!;
IProperty sku = entity.FindProperty(nameof(Product.Sku))!;

Console.WriteLine($"Sku max length: {sku.GetMaxLength()}");
Console.WriteLine($"Sku required: {!sku.IsNullable}");
Console.WriteLine($"Index on Sku unique: {entity.GetIndexes().Single().IsUnique}");
Console.WriteLine($"Table name: {entity.GetTableName()}");

public class Product
{
    public int Id { get; set; }
    public string Sku { get; set; } = string.Empty;
}

public class ShopContext : DbContext
{
    public DbSet<Product> Products => Set<Product>();

    protected override void OnConfiguring(DbContextOptionsBuilder options) =>
        options.UseSqlite("DataSource=:memory:");

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<Product>(entity =>
        {
            entity.ToTable("catalog_products");
            entity.Property(p => p.Sku).HasMaxLength(12).IsRequired();
            entity.HasIndex(p => p.Sku).IsUnique();
        });
    }
}
```

**Expected output**

```text
Sku max length: 12
Sku required: True
Index on Sku unique: True
Table name: catalog_products
```

### Migrations

A migration is a C# class that describes one schema change. The `dotnet ef` command generates it from the model. `Database.GetMigrations` returns the migrations that the assembly contains. This program prints that count. The project has no migration files, so the count is 0. Use migrations instead of `EnsureCreated` for a database that already holds data, because `EnsureCreated` cannot apply later changes.

Requires NuGet packages `Microsoft.EntityFrameworkCore.Sqlite` version 10.0.7 and `SQLitePCLRaw.lib.e_sqlite3` version 2.1.14.
```csharp
using Microsoft.EntityFrameworkCore;

using var db = new ShopContext();
int migrationCount = db.Database.GetMigrations().Count();
Console.WriteLine($"Migrations in this assembly: {migrationCount}");

public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
}

public class ShopContext : DbContext
{
    public DbSet<Product> Products => Set<Product>();

    protected override void OnConfiguring(DbContextOptionsBuilder options) =>
        options.UseSqlite("DataSource=:memory:");
}
```

**Expected output**

```text
Migrations in this assembly: 0
```

The `dotnet ef` command below creates the first migration. It runs in a project whose `ShopContext` class has a `Product` entity and a `Data Source=shop.db` connection. The `migrations add` command writes the migration files into the project. Each generated file name starts with a timestamp. The `database update` command then applies every pending migration to the database.

Requires NuGet package `Microsoft.EntityFrameworkCore.Design` version 10.0.7 and the `dotnet-ef` tool version 10.0.7.
```powershell
dotnet ef migrations add InitialCreate
```

**Expected output**

```text
Build started...
Build succeeded.
Done. To undo this action, use 'ef migrations remove'
```

### LINQ-to-SQL translation

EF Core translates the expression tree of a LINQ query into SQL. A predicate such as `StartsWith` becomes a `LIKE` clause, and a comparison becomes a `WHERE` condition. `ToQueryString` returns that SQL for inspection, with the parameter values written inline. SQLite stores `decimal` values as text, so EF Core compares them with the `ef_compare` function. Other providers produce different SQL for the same query. The query below does not run until it is enumerated.

Requires NuGet packages `Microsoft.EntityFrameworkCore.Sqlite` version 10.0.7 and `SQLitePCLRaw.lib.e_sqlite3` version 2.1.14.
```csharp
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;

using var connection = new SqliteConnection("DataSource=:memory:");
connection.Open();
var options = new DbContextOptionsBuilder<ShopContext>().UseSqlite(connection).Options;

using var context = new ShopContext(options);
context.Database.EnsureCreated();

var query = context.Products
    .Where(p => p.Name.StartsWith("Te") && p.Price > 3)
    .OrderBy(p => p.Name)
    .Select(p => new { p.Name, p.Price });

Console.WriteLine(query.ToQueryString());

public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
}

public class ShopContext(DbContextOptions<ShopContext> options) : DbContext(options)
{
    public DbSet<Product> Products => Set<Product>();
}
```

**Expected output**

```text
SELECT "p"."Name", "p"."Price"
FROM "Products" AS "p"
WHERE "p"."Name" LIKE 'Te%' AND ef_compare("p"."Price", '3.0') > 0
ORDER BY "p"."Name"
```

### Query optimization

A query that returns only the columns it needs reads less data and tracks fewer objects. `Select` projects the columns into an anonymous type or a DTO, and `AsNoTracking` skips the change tracker for read-only results. This example seeds two products, reads them in a new context, and prints the SQL and the tracked entity count.

Requires NuGet packages `Microsoft.EntityFrameworkCore.Sqlite` version 10.0.7 and `SQLitePCLRaw.lib.e_sqlite3` version 2.1.14.
```csharp
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;

using var connection = new SqliteConnection("DataSource=:memory:");
connection.Open();
var options = new DbContextOptionsBuilder<ShopContext>().UseSqlite(connection).Options;

using (var seed = new ShopContext(options))
{
    seed.Database.EnsureCreated();
    seed.Products.Add(new Product { Name = "Tea", Price = 4 });
    seed.Products.Add(new Product { Name = "Coffee", Price = 5 });
    seed.SaveChanges();
}

using var reader = new ShopContext(options);
var names = reader.Products
    .AsNoTracking()
    .Where(p => p.Price > 3)
    .Select(p => p.Name);

Console.WriteLine(names.ToQueryString());
Console.WriteLine($"Names: {string.Join(", ", names.ToList())}");
Console.WriteLine($"Tracked entities: {reader.ChangeTracker.Entries().Count()}");

public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
}

public class ShopContext(DbContextOptions<ShopContext> options) : DbContext(options)
{
    public DbSet<Product> Products => Set<Product>();
}
```

**Expected output**

```text
SELECT "p"."Name"
FROM "Products" AS "p"
WHERE ef_compare("p"."Price", '3.0') > 0
Names: Tea, Coffee
Tracked entities: 0
```

### Eager loading

Eager loading reads related rows in the same query with `Include`. EF Core joins the related table, so one query returns the blogs and their posts. The example checks the SQL for a `LEFT JOIN` and then prints the number of posts loaded.

Requires NuGet packages `Microsoft.EntityFrameworkCore.Sqlite` version 10.0.7 and `SQLitePCLRaw.lib.e_sqlite3` version 2.1.14.
```csharp
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;

using var connection = new SqliteConnection("DataSource=:memory:");
connection.Open();
var options = new DbContextOptionsBuilder<BlogContext>().UseSqlite(connection).Options;

using (var seed = new BlogContext(options))
{
    seed.Database.EnsureCreated();
    var blog = new Blog { Title = "Tech" };
    blog.Posts.Add(new Post { Title = "Generics" });
    blog.Posts.Add(new Post { Title = "LINQ" });
    seed.Blogs.Add(blog);
    seed.SaveChanges();
}

using var reader = new BlogContext(options);
var query = reader.Blogs.Include(b => b.Posts);
Console.WriteLine($"Joined in one query: {query.ToQueryString().Contains("LEFT JOIN")}");

var blogs = query.ToList();
Console.WriteLine($"Posts loaded: {blogs.Sum(b => b.Posts.Count)}");

public class Blog
{
    public int Id { get; set; }
    public string Title { get; set; } = string.Empty;
    public List<Post> Posts { get; } = new();
}

public class Post
{
    public int Id { get; set; }
    public string Title { get; set; } = string.Empty;
    public int BlogId { get; set; }
    public Blog? Blog { get; set; }
}

public class BlogContext(DbContextOptions<BlogContext> options) : DbContext(options)
{
    public DbSet<Blog> Blogs => Set<Blog>();
    public DbSet<Post> Posts => Set<Post>();
}
```

**Expected output**

```text
Joined in one query: True
Posts loaded: 2
```

### Lazy loading

Lazy loading reads a navigation property the first time code accesses it. The `UseLazyLoadingProxies` option creates proxy subclasses that load on access, so navigation properties must be `virtual`. Each access that needs rows runs a query, which makes lazy loading easy to misuse inside loops. The context must still be open when the property is read.

Requires NuGet packages `Microsoft.EntityFrameworkCore.Proxies` version 10.0.7, `Microsoft.EntityFrameworkCore.Sqlite` version 10.0.7, and `SQLitePCLRaw.lib.e_sqlite3` version 2.1.14.
```csharp
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;

using var connection = new SqliteConnection("DataSource=:memory:");
connection.Open();
var options = new DbContextOptionsBuilder<BlogContext>()
    .UseSqlite(connection)
    .UseLazyLoadingProxies()
    .Options;

using (var seed = new BlogContext(options))
{
    seed.Database.EnsureCreated();
    var blog = new Blog { Title = "Tech" };
    blog.Posts.Add(new Post { Title = "Generics" });
    blog.Posts.Add(new Post { Title = "LINQ" });
    seed.Blogs.Add(blog);
    seed.SaveChanges();
}

using var reader = new BlogContext(options);
var loaded = reader.Blogs.Single();
Console.WriteLine($"Loaded blog is a proxy: {loaded.GetType() != typeof(Blog)}");
Console.WriteLine($"Posts after lazy load: {loaded.Posts.Count}");

public class Blog
{
    public int Id { get; set; }
    public string Title { get; set; } = string.Empty;
    public virtual List<Post> Posts { get; } = new();
}

public class Post
{
    public int Id { get; set; }
    public string Title { get; set; } = string.Empty;
    public int BlogId { get; set; }
    public virtual Blog? Blog { get; set; }
}

public class BlogContext(DbContextOptions<BlogContext> options) : DbContext(options)
{
    public DbSet<Blog> Blogs => Set<Blog>();
    public DbSet<Post> Posts => Set<Post>();
}
```

**Expected output**

```text
Loaded blog is a proxy: True
Posts after lazy load: 2
```

### Explicit loading

Explicit loading reads a navigation property on demand with the `Entry` API. The code decides when each related collection loads, and it does not need `virtual` members or proxies. `Collection(...).Load()` runs one query for the collection, and `IsLoaded` reports whether the load already happened.

Requires NuGet packages `Microsoft.EntityFrameworkCore.Sqlite` version 10.0.7 and `SQLitePCLRaw.lib.e_sqlite3` version 2.1.14.
```csharp
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;

using var connection = new SqliteConnection("DataSource=:memory:");
connection.Open();
var options = new DbContextOptionsBuilder<BlogContext>().UseSqlite(connection).Options;

using (var seed = new BlogContext(options))
{
    seed.Database.EnsureCreated();
    var blog = new Blog { Title = "Tech" };
    blog.Posts.Add(new Post { Title = "Generics" });
    blog.Posts.Add(new Post { Title = "LINQ" });
    seed.Blogs.Add(blog);
    seed.SaveChanges();
}

using var reader = new BlogContext(options);
var blogEntry = reader.Blogs.Single();
Console.WriteLine($"Posts loaded before: {reader.Entry(blogEntry).Collection(b => b.Posts).IsLoaded}");

reader.Entry(blogEntry).Collection(b => b.Posts).Load();
Console.WriteLine($"Posts loaded after: {reader.Entry(blogEntry).Collection(b => b.Posts).IsLoaded}");
Console.WriteLine($"Posts count: {blogEntry.Posts.Count}");

public class Blog
{
    public int Id { get; set; }
    public string Title { get; set; } = string.Empty;
    public List<Post> Posts { get; } = new();
}

public class Post
{
    public int Id { get; set; }
    public string Title { get; set; } = string.Empty;
    public int BlogId { get; set; }
    public Blog? Blog { get; set; }
}

public class BlogContext(DbContextOptions<BlogContext> options) : DbContext(options)
{
    public DbSet<Blog> Blogs => Set<Blog>();
    public DbSet<Post> Posts => Set<Post>();
}
```

**Expected output**

```text
Posts loaded before: False
Posts loaded after: True
Posts count: 2
```

### Transactions

A transaction groups several statements so that either all of them or none of them take effect. `Database.BeginTransaction` starts one on the context's connection, `Commit` makes the changes permanent, and `Rollback` discards them. The example rolls back one insert and commits a second insert, then counts the rows after each step. A rollback does not detach the entities that the context saved, so the example clears the change tracker before the second insert.

Requires NuGet packages `Microsoft.EntityFrameworkCore.Sqlite` version 10.0.7 and `SQLitePCLRaw.lib.e_sqlite3` version 2.1.14.
```csharp
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;

using var connection = new SqliteConnection("DataSource=:memory:");
connection.Open();
var options = new DbContextOptionsBuilder<ShopContext>().UseSqlite(connection).Options;

using var context = new ShopContext(options);
context.Database.EnsureCreated();

using (var transaction = context.Database.BeginTransaction())
{
    context.Products.Add(new Product { Name = "Tea", Price = 4 });
    context.SaveChanges();
    transaction.Rollback();
}
Console.WriteLine($"Count after rollback: {context.Products.Count()}");

// The rolled-back product is still tracked, and SQLite reuses its key, so clear the tracker.
context.ChangeTracker.Clear();

using (var transaction = context.Database.BeginTransaction())
{
    context.Products.Add(new Product { Name = "Coffee", Price = 5 });
    context.SaveChanges();
    transaction.Commit();
}
Console.WriteLine($"Count after commit: {context.Products.Count()}");

public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
}

public class ShopContext(DbContextOptions<ShopContext> options) : DbContext(options)
{
    public DbSet<Product> Products => Set<Product>();
}
```

**Expected output**

```text
Count after rollback: 0
Count after commit: 1
```

### Optimistic concurrency

Optimistic concurrency lets two readers load the same row without locking it. Each update includes the original value of a concurrency token in its `WHERE` clause. If another writer changed the row first, the update matches no rows, and EF Core throws `DbUpdateConcurrencyException`. The example loads one product in two contexts, saves a change from the first context, and then saves a conflicting change from the second context.

Requires NuGet packages `Microsoft.EntityFrameworkCore.Sqlite` version 10.0.7 and `SQLitePCLRaw.lib.e_sqlite3` version 2.1.14.
```csharp
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;

using var connection = new SqliteConnection("DataSource=:memory:");
connection.Open();
var options = new DbContextOptionsBuilder<ShopContext>().UseSqlite(connection).Options;

using (var seed = new ShopContext(options))
{
    seed.Database.EnsureCreated();
    seed.Products.Add(new Product { Name = "Tea", Stock = 10 });
    seed.SaveChanges();
}

using var first = new ShopContext(options);
using var second = new ShopContext(options);
var firstCopy = first.Products.Single();
var secondCopy = second.Products.Single();

firstCopy.Stock = 9;
first.SaveChanges();

secondCopy.Stock = 8;
try
{
    second.SaveChanges();
    Console.WriteLine("Saved without conflict");
}
catch (DbUpdateConcurrencyException)
{
    Console.WriteLine("Concurrency conflict detected");
}

using var check = new ShopContext(options);
Console.WriteLine($"Stock in database: {check.Products.Single().Stock}");

public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public int Stock { get; set; }
}

public class ShopContext(DbContextOptions<ShopContext> options) : DbContext(options)
{
    public DbSet<Product> Products => Set<Product>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<Product>()
            .Property(p => p.Stock)
            .IsConcurrencyToken();
    }
}
```

**Expected output**

```text
Concurrency conflict detected
Stock in database: 9
```

### Connection pooling

Connection pooling reuses open connections instead of opening a new one for each request. ADO.NET providers pool connections by default for most database servers. EF Core adds a second pool for `DbContext` instances, which `AddDbContextPool` enables, so the context object is reused after it is returned to the pool. This example registers a pooled context, resolves it in two scopes, and compares the instances.

Requires NuGet packages `Microsoft.EntityFrameworkCore.Sqlite` version 10.0.7 and `SQLitePCLRaw.lib.e_sqlite3` version 2.1.14.
```csharp
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.DependencyInjection;

var services = new ServiceCollection();
services.AddDbContextPool<ShopContext>(options => options.UseSqlite("DataSource=:memory:"));
using var provider = services.BuildServiceProvider();

ShopContext first;
using (var scope = provider.CreateScope())
{
    first = scope.ServiceProvider.GetRequiredService<ShopContext>();
}

ShopContext second;
using (var scope = provider.CreateScope())
{
    second = scope.ServiceProvider.GetRequiredService<ShopContext>();
}

Console.WriteLine($"Same pooled instance: {ReferenceEquals(first, second)}");

public class ShopContext(DbContextOptions<ShopContext> options) : DbContext(options)
{
    public DbSet<Product> Products => Set<Product>();
}

public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
}
```

**Expected output**

```text
Same pooled instance: True
```

### Compiled queries

A compiled query translates the LINQ expression once and reuses the translation on later calls. `EF.CompileQuery` returns a delegate that takes the context and the parameters. `EF.CompileAsyncQuery` returns the asynchronous form. Compiled queries help when one query runs many times in a hot path.

Requires NuGet packages `Microsoft.EntityFrameworkCore.Sqlite` version 10.0.7 and `SQLitePCLRaw.lib.e_sqlite3` version 2.1.14.
```csharp
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;

using var connection = new SqliteConnection("DataSource=:memory:");
connection.Open();
var options = new DbContextOptionsBuilder<ShopContext>().UseSqlite(connection).Options;

using (var seed = new ShopContext(options))
{
    seed.Database.EnsureCreated();
    seed.Products.Add(new Product { Name = "Tea", Price = 4 });
    seed.Products.Add(new Product { Name = "Coffee", Price = 5 });
    seed.SaveChanges();
}

using var context = new ShopContext(options);
foreach (Product product in ProductQueries.PricierThan(context, 4.5m))
{
    Console.WriteLine(product.Name);
}

public static class ProductQueries
{
    public static readonly Func<ShopContext, decimal, IEnumerable<Product>> PricierThan =
        EF.CompileQuery((ShopContext context, decimal minimum) =>
            context.Products.Where(p => p.Price > minimum));
}

public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
}

public class ShopContext(DbContextOptions<ShopContext> options) : DbContext(options)
{
    public DbSet<Product> Products => Set<Product>();
}
```

**Expected output**

```text
Coffee
```

### Raw SQL

Raw SQL runs a statement you write when LINQ cannot express the query or when the database offers a feature that EF Core does not wrap. `FromSql` maps the result to an entity type, and `ExecuteSql` runs a statement that changes rows and returns the count. Interpolated values become parameters, so the values do not change the SQL text.

Requires NuGet packages `Microsoft.EntityFrameworkCore.Sqlite` version 10.0.7 and `SQLitePCLRaw.lib.e_sqlite3` version 2.1.14.
```csharp
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;

using var connection = new SqliteConnection("DataSource=:memory:");
connection.Open();
var options = new DbContextOptionsBuilder<ShopContext>().UseSqlite(connection).Options;

using var context = new ShopContext(options);
context.Database.EnsureCreated();
context.Products.Add(new Product { Name = "Tea", Price = 4 });
context.Products.Add(new Product { Name = "Coffee", Price = 5 });
context.SaveChanges();

decimal minimum = 4m;
var expensive = context.Products
    .FromSql($"SELECT Id, Name, Price FROM Products WHERE Price > {minimum}")
    .OrderBy(p => p.Name)
    .ToList();
foreach (Product product in expensive)
{
    Console.WriteLine(product.Name);
}

string name = "Coffee";
int updated = context.Database.ExecuteSql($"UPDATE Products SET Price = Price + 1 WHERE Name = {name}");
Console.WriteLine($"Updated rows: {updated}");

public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
}

public class ShopContext(DbContextOptions<ShopContext> options) : DbContext(options)
{
    public DbSet<Product> Products => Set<Product>();
}
```

**Expected output**

```text
Coffee
Updated rows: 1
```

### Indexing

An index lets the database find rows without reading the whole table. Indexes speed up reads on the indexed columns and add work to every insert and update, so index only the columns that queries filter or join on often. The fluent API declares an index with `HasIndex`, and `IsUnique` makes the database reject duplicate values. This example lists the indexes that the model defines.

Requires NuGet packages `Microsoft.EntityFrameworkCore.Sqlite` version 10.0.7 and `SQLitePCLRaw.lib.e_sqlite3` version 2.1.14.
```csharp
using Microsoft.EntityFrameworkCore;

using var db = new ShopContext();
var entity = db.Model.FindEntityType(typeof(Product))!;

foreach (var index in entity.GetIndexes().OrderBy(i => i.GetDatabaseName()))
{
    string columns = string.Join(", ", index.Properties.Select(p => p.Name));
    Console.WriteLine($"{index.GetDatabaseName()} on ({columns}) unique: {index.IsUnique}");
}

public class Product
{
    public int Id { get; set; }
    public string Sku { get; set; } = string.Empty;
    public string Name { get; set; } = string.Empty;
}

public class ShopContext : DbContext
{
    public DbSet<Product> Products => Set<Product>();

    protected override void OnConfiguring(DbContextOptionsBuilder options) =>
        options.UseSqlite("DataSource=:memory:");

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<Product>()
            .HasIndex(p => p.Sku)
            .IsUnique();

        modelBuilder.Entity<Product>()
            .HasIndex(p => p.Name);
    }
}
```

**Expected output**

```text
IX_Products_Name on (Name) unique: False
IX_Products_Sku on (Sku) unique: True
```

### Database normalization

Normalization stores each fact once. A customer's name belongs in the `Customers` table, and each `Orders` row refers to its customer through a foreign key. The schema then holds one copy of the name, so a change to it touches one row. This example reads the model and shows that `Orders` refers to `Customers` through `CustomerId`, and that the customer details are not copied into orders.

Requires NuGet packages `Microsoft.EntityFrameworkCore.Sqlite` version 10.0.7 and `SQLitePCLRaw.lib.e_sqlite3` version 2.1.14.
```csharp
using Microsoft.EntityFrameworkCore;

using var db = new ShopContext();
var orderType = db.Model.FindEntityType(typeof(Order))!;
var foreignKey = orderType.GetForeignKeys().Single();

Console.WriteLine($"Order references {foreignKey.PrincipalEntityType.ClrType.Name} through {foreignKey.Properties[0].Name}");
Console.WriteLine($"Order columns: {string.Join(", ", orderType.GetProperties().Select(p => p.Name).OrderBy(n => n))}");
Console.WriteLine($"Customer columns: {string.Join(", ", db.Model.FindEntityType(typeof(Customer))!.GetProperties().Select(p => p.Name).OrderBy(n => n))}");

public class Customer
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
}

public class Order
{
    public int Id { get; set; }
    public int CustomerId { get; set; }
    public Customer? Customer { get; set; }
    public decimal Total { get; set; }
}

public class ShopContext : DbContext
{
    public DbSet<Customer> Customers => Set<Customer>();
    public DbSet<Order> Orders => Set<Order>();

    protected override void OnConfiguring(DbContextOptionsBuilder options) =>
        options.UseSqlite("DataSource=:memory:");
}
```

**Expected output**

```text
Order references Customer through CustomerId
Order columns: CustomerId, Id, Total
Customer columns: Email, Id, Name
```

### SQL performance

The number of round trips to the database often matters more than the speed of one query. A loop that loads a collection for each parent row runs one query per row, which is the N+1 pattern. `Include` replaces those queries with one joined query. A `DbCommandInterceptor` counts each reader command, so the example can compare the two approaches.

Requires NuGet packages `Microsoft.EntityFrameworkCore.Sqlite` version 10.0.7 and `SQLitePCLRaw.lib.e_sqlite3` version 2.1.14.
```csharp
using System.Data.Common;
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Diagnostics;

var counter = new ReaderCounter();
using var connection = new SqliteConnection("DataSource=:memory:");
connection.Open();
var options = new DbContextOptionsBuilder<BlogContext>()
    .UseSqlite(connection)
    .AddInterceptors(counter)
    .Options;

using (var seed = new BlogContext(options))
{
    seed.Database.EnsureCreated();
    for (int i = 1; i <= 3; i++)
    {
        var blog = new Blog { Title = $"Blog {i}" };
        blog.Posts.Add(new Post { Title = $"Post {i}" });
        seed.Blogs.Add(blog);
    }
    seed.SaveChanges();
}

using (var loopContext = new BlogContext(options))
{
    counter.Count = 0;
    var blogs = loopContext.Blogs.ToList();
    foreach (var blog in blogs)
    {
        loopContext.Entry(blog).Collection(b => b.Posts).Load();
    }
    Console.WriteLine($"Queries without Include: {counter.Count}");
}

using (var includeContext = new BlogContext(options))
{
    counter.Count = 0;
    var blogs = includeContext.Blogs.Include(b => b.Posts).ToList();
    Console.WriteLine($"Queries with Include: {counter.Count}");
}

public class ReaderCounter : DbCommandInterceptor
{
    public int Count { get; set; }

    public override InterceptionResult<DbDataReader> ReaderExecuting(
        DbCommand command, CommandEventData eventData, InterceptionResult<DbDataReader> result)
    {
        Count++;
        return result;
    }
}

public class Blog
{
    public int Id { get; set; }
    public string Title { get; set; } = string.Empty;
    public List<Post> Posts { get; } = new();
}

public class Post
{
    public int Id { get; set; }
    public string Title { get; set; } = string.Empty;
    public int BlogId { get; set; }
    public Blog? Blog { get; set; }
}

public class BlogContext(DbContextOptions<BlogContext> options) : DbContext(options)
{
    public DbSet<Blog> Blogs => Set<Blog>();
    public DbSet<Post> Posts => Set<Post>();
}
```

**Expected output**

```text
Queries without Include: 4
Queries with Include: 1
```

### Repository pattern tradeoffs

A repository hides the query code behind an interface, so business code asks for `FindByName` and does not write LINQ. The benefit is one place for queries and an easy fake for tests. The cost is an extra layer that hides features such as `Include`, projections, and `AsNoTracking` unless the repository exposes them. `DbSet` already acts as a repository, so add a repository only when it removes real duplication or gives the domain a clearer API.

Requires NuGet packages `Microsoft.EntityFrameworkCore.Sqlite` version 10.0.7 and `SQLitePCLRaw.lib.e_sqlite3` version 2.1.14.
```csharp
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;

using var connection = new SqliteConnection("DataSource=:memory:");
connection.Open();
var options = new DbContextOptionsBuilder<ShopContext>().UseSqlite(connection).Options;

using var context = new ShopContext(options);
context.Database.EnsureCreated();
context.Products.Add(new Product { Name = "Tea", Price = 4 });
context.SaveChanges();

IProductRepository repository = new ProductRepository(context);
Product? found = repository.FindByName("Tea");
Console.WriteLine($"Found: {found?.Name ?? "none"}");

public interface IProductRepository
{
    Product? FindByName(string name);
}

public class ProductRepository(ShopContext context) : IProductRepository
{
    public Product? FindByName(string name) =>
        context.Products.FirstOrDefault(p => p.Name == name);
}

public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
}

public class ShopContext(DbContextOptions<ShopContext> options) : DbContext(options)
{
    public DbSet<Product> Products => Set<Product>();
}
```

**Expected output**

```text
Found: Tea
```

### Unit of Work

A unit of work collects several changes and commits them with one `SaveChanges` call. The `DbContext` already tracks changes and commits them together, so a small wrapper such as `IUnitOfWork` gives application code one place to commit. The wrapper returns the number of rows written, which lets a caller check the result.

Requires NuGet packages `Microsoft.EntityFrameworkCore.Sqlite` version 10.0.7 and `SQLitePCLRaw.lib.e_sqlite3` version 2.1.14.
```csharp
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;

using var connection = new SqliteConnection("DataSource=:memory:");
connection.Open();
var options = new DbContextOptionsBuilder<ShopContext>().UseSqlite(connection).Options;

using var context = new ShopContext(options);
context.Database.EnsureCreated();

IUnitOfWork unitOfWork = new UnitOfWork(context);
context.Products.Add(new Product { Name = "Tea", Price = 4 });
context.Products.Add(new Product { Name = "Coffee", Price = 5 });

int rows = unitOfWork.Complete();
Console.WriteLine($"Rows written: {rows}");
Console.WriteLine($"Products in database: {context.Products.Count()}");

public interface IUnitOfWork
{
    int Complete();
}

public class UnitOfWork(ShopContext context) : IUnitOfWork
{
    public int Complete() => context.SaveChanges();
}

public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
}

public class ShopContext(DbContextOptions<ShopContext> options) : DbContext(options)
{
    public DbSet<Product> Products => Set<Product>();
}
```

**Expected output**

```text
Rows written: 2
Products in database: 2
```

### Distributed transactions

A distributed transaction spans more than one resource, such as two databases or a database and a message broker. `TransactionScope` starts an ambient transaction, and resources that join it commit or roll back together. SQLite does not support promotion to a distributed transaction, so this example shows only the ambient transaction. Across services, the saga and outbox patterns in topic 17 avoid holding a distributed transaction open.

```csharp
using System.Transactions;

using var scope = new TransactionScope();
Console.WriteLine($"Ambient transaction: {Transaction.Current is not null}");
Console.WriteLine($"Status: {Transaction.Current!.TransactionInformation.Status}");
scope.Complete();
Console.WriteLine("Scope completed");
```

**Expected output**

```text
Ambient transaction: True
Status: Active
Scope completed
```

## Common pitfalls

- Sharing one `DbContext` between threads or between concurrent tasks. Symptom: an `InvalidOperationException` that says a second operation started on the context before the first finished. Fix: create one context for each request or unit of work, and await each operation before starting the next one on that context.
- Using a context after it is disposed. Symptom: an `ObjectDisposedException` at the first query or save. Fix: keep the context inside its `using` scope, or register it with a scoped lifetime in ASP.NET Core.
- Calling `ToList` before `Where`. Symptom: the database returns every row, and the filter runs in memory, which is slow on large tables. Fix: keep the query as `IQueryable` and call `ToList` or `FirstOrDefault` last.
- Calling a C# method inside a query that EF Core cannot translate. Symptom: an `InvalidOperationException` that says the expression could not be translated to SQL. Fix: compute the value before the query, or rewrite the predicate with operators that translate.
- Loading related rows inside a loop. Symptom: one query for each parent row, which slows requests as the data grows. Fix: use `Include` to load the rows in one query.
- Leaving change tracking on for read-only queries. Symptom: higher memory use and slower reads for large result sets. Fix: add `AsNoTracking` to the query.
- Skipping a concurrency token on data that several users edit. Symptom: the last writer silently overwrites earlier changes. Fix: add a concurrency token or a row version column and catch `DbUpdateConcurrencyException`.
- Reading a navigation property that was not loaded. Symptom: an empty collection or a null reference, with no error. Fix: load the navigation with `Include`, `Entry(...).Collection(...).Load()`, or lazy loading, and check `IsLoaded` when in doubt.
- Using `EnsureCreated` on a database that later needs schema changes. Symptom: `EnsureCreated` skips the database when it already exists, so the new columns never appear. Fix: use migrations for any database that changes after its first release.
- Interpolating user input into `FromSqlRaw` with string concatenation. Symptom: SQL injection. Fix: use `FromSql` with an interpolated string, which turns the values into parameters.

## Mastery challenge

Build a database-backed order management system with concurrency control.
