# Roslyn and Compiler Development

## Concept

Roslyn is the open-source compiler platform for C#. Its APIs expose each stage of compilation to your code, so a program can read source text, inspect what the code means, and emit Common Intermediate Language (CIL) and metadata. The `Microsoft.CodeAnalysis.CSharp` NuGet package provides these APIs for C#. Tools such as code editors and build analyzers rely on the same APIs, so the code you write against them behaves like the compiler itself.

A compilation runs in stages. The lexer splits source text into tokens. The parser groups tokens into syntax trees that keep every character, including whitespace and comments. Binding attaches names and types to the tree and produces symbols and a semantic model. Emit writes an assembly from the bound result. Each stage can run alone, which lets an editor parse a file on every keystroke without binding the whole solution.

Extensions plug into the same pipeline. An analyzer walks syntax trees and semantic models and reports diagnostics. A code fix turns a diagnostic into an edit of the source text. A source generator adds new source files to a compilation before binding. An incremental generator caches the result of each step, so a change to one file does not rerun every generator. The C# language specification defines the rules that Roslyn implements, and each `LanguageVersion` enables a set of those rules.

The examples on this page are console programs. Each one builds its input in a string, runs one Roslyn stage, and prints results. Analyzer, code fix, and generator examples run in the same process by calling the Roslyn driver APIs, so no separate project or build step is needed to see their output.

## Syntax

```text
SyntaxTree <tree-name> = CSharpSyntaxTree.ParseText(<source-text>, <parse-options>);
CSharpCompilation <compilation-name> = CSharpCompilation.Create(<assembly-name>, <syntax-trees>, <metadata-references>, <compilation-options>);
[DiagnosticAnalyzer(LanguageNames.CSharp)] public sealed class <analyzer-name> : DiagnosticAnalyzer { ... }
[Generator] public sealed class <generator-name> : IIncrementalGenerator { ... }
```

`ParseText` builds a syntax tree from source text, and the optional parse options select a language version. `CSharpCompilation.Create` combines syntax trees and metadata references into a compilation. An analyzer derives from `DiagnosticAnalyzer`, and a generator implements `IIncrementalGenerator`. The `[Generator]` attribute marks a generator class for tools that search for generators. Roslyn does not require the attribute to run a generator.

## Use cases

### Compiler architecture

Roslyn exposes the compiler as a set of objects. A `CSharpCompilation` holds the syntax trees, the references, and the options for one build. This program creates a compilation from one source file, counts its parts, and emits it to a memory stream. The `Main` method is empty because the compilation references only the core library, which lacks `System.Console`. Raw string literals need C# 11 (.NET 7).

Requires NuGet package `Microsoft.CodeAnalysis.CSharp` version 5.13.0.

```csharp
using Microsoft.CodeAnalysis;
using Microsoft.CodeAnalysis.CSharp;
using Microsoft.CodeAnalysis.Emit;

string source = """
    class Program
    {
        static void Main() { }
    }
    """;

SyntaxTree tree = CSharpSyntaxTree.ParseText(source);
CSharpCompilation compilation = CSharpCompilation.Create(
    "Demo",
    new[] { tree },
    new[] { MetadataReference.CreateFromFile(typeof(object).Assembly.Location) },
    new CSharpCompilationOptions(OutputKind.ConsoleApplication));

Console.WriteLine($"Syntax trees: {compilation.SyntaxTrees.Length}");
Console.WriteLine($"References: {compilation.References.Count()}");
Console.WriteLine($"Parse errors: {tree.GetDiagnostics().Count()}");
Console.WriteLine($"Compile errors: {compilation.GetDiagnostics().Count(d => d.Severity == DiagnosticSeverity.Error)}");

using var output = new MemoryStream();
EmitResult result = compilation.Emit(output);
Console.WriteLine($"Emit succeeded: {result.Success}");
```

**Expected output**

```text
Syntax trees: 1
References: 1
Parse errors: 0
Compile errors: 0
Emit succeeded: True
```

### Lexical analysis

Lexical analysis turns text into tokens. Each token has a kind, such as `IntKeyword` or `IdentifierToken`, and the text it covers. `DescendantTokens` walks every token in the tree in source order, including the end-of-file token that marks the end of the input.

Requires NuGet package `Microsoft.CodeAnalysis.CSharp` version 5.13.0.

```csharp
using Microsoft.CodeAnalysis;
using Microsoft.CodeAnalysis.CSharp;

SyntaxTree tree = CSharpSyntaxTree.ParseText("int total = 40 + 2;");

foreach (SyntaxToken token in tree.GetRoot().DescendantTokens())
{
    Console.WriteLine($"{token.Kind()} '{token.Text}'");
}
```

**Expected output**

```text
IntKeyword 'int'
IdentifierToken 'total'
EqualsToken '='
NumericLiteralToken '40'
PlusToken '+'
NumericLiteralToken '2'
SemicolonToken ';'
EndOfFileToken ''
```

### Parsing

The parser reports syntax errors as diagnostics on the tree. It still builds a tree for invalid code, and it marks the missing part with an empty node. This program parses an assignment with no value after the equals sign and prints each error code with its position in the source text.

Requires NuGet package `Microsoft.CodeAnalysis.CSharp` version 5.13.0.

```csharp
using Microsoft.CodeAnalysis;
using Microsoft.CodeAnalysis.CSharp;

SyntaxTree tree = CSharpSyntaxTree.ParseText("int total = ;");

foreach (Diagnostic diagnostic in tree.GetDiagnostics())
{
    Console.WriteLine($"{diagnostic.Id} at character {diagnostic.Location.SourceSpan.Start}");
}
```

**Expected output**

```text
CS1525 at character 12
```

### Abstract syntax trees

An abstract syntax tree (AST) keeps the parts of a statement that matter to the meaning of the code and drops punctuation. Roslyn's syntax nodes form an AST. A `BinaryExpressionSyntax` node has a `Left` operand, an operator token, and a `Right` operand. The expression below is `1 + 2`, which Roslyn represents as an `AddExpression` node.

Requires NuGet package `Microsoft.CodeAnalysis.CSharp` version 5.13.0.

```csharp
using Microsoft.CodeAnalysis;
using Microsoft.CodeAnalysis.CSharp;
using Microsoft.CodeAnalysis.CSharp.Syntax;

SyntaxTree tree = CSharpSyntaxTree.ParseText("var total = 1 + 2;");
BinaryExpressionSyntax expression = tree.GetRoot()
    .DescendantNodes()
    .OfType<BinaryExpressionSyntax>()
    .Single();

Console.WriteLine($"Kind: {expression.Kind()}");
Console.WriteLine($"Left: {expression.Left}");
Console.WriteLine($"Operator: {expression.OperatorToken.Text}");
Console.WriteLine($"Right: {expression.Right}");
```

**Expected output**

```text
Kind: AddExpression
Left: 1
Operator: +
Right: 2
```

### Syntax trees

A syntax tree is lossless. `ToFullString` returns the exact input text, including spaces, line breaks, and comments, because comments and whitespace are stored as trivia on the nearest token. Code that rewrites a tree can keep the trivia or drop it, and a round trip proves that the parser lost nothing.

Requires NuGet package `Microsoft.CodeAnalysis.CSharp` version 5.13.0.

```csharp
using Microsoft.CodeAnalysis;
using Microsoft.CodeAnalysis.CSharp;

string source = "int  x = 1; // keep this comment";
SyntaxTree tree = CSharpSyntaxTree.ParseText(source);

Console.WriteLine($"Round trip equal: {tree.GetRoot().ToFullString() == source}");
Console.WriteLine($"Single-line comments: {tree.GetRoot().DescendantTrivia().Count(t => t.IsKind(SyntaxKind.SingleLineCommentTrivia))}");
```

**Expected output**

```text
Round trip equal: True
Single-line comments: 1
```

### Semantic models

A syntax tree shows what the code looks like. A semantic model shows what the code means. It answers questions such as the type of an expression and the symbol that a name refers to. The model comes from a compilation, and it works only on syntax trees that belong to that compilation. The example asks for the type of `count * 2` before and after the implicit conversion to `long`.

Requires NuGet package `Microsoft.CodeAnalysis.CSharp` version 5.13.0.

```csharp
using Microsoft.CodeAnalysis;
using Microsoft.CodeAnalysis.CSharp;
using Microsoft.CodeAnalysis.CSharp.Syntax;

string source = """
    class Program
    {
        static void Main()
        {
            int count = 3;
            long total = count * 2;
        }
    }
    """;

SyntaxTree tree = CSharpSyntaxTree.ParseText(source);
CSharpCompilation compilation = CSharpCompilation.Create(
    "Demo",
    new[] { tree },
    new[] { MetadataReference.CreateFromFile(typeof(object).Assembly.Location) },
    new CSharpCompilationOptions(OutputKind.DynamicallyLinkedLibrary));
SemanticModel model = compilation.GetSemanticModel(tree);

ExpressionSyntax product = tree.GetRoot()
    .DescendantNodes()
    .OfType<VariableDeclaratorSyntax>()
    .Last()
    .Initializer!
    .Value;
TypeInfo info = model.GetTypeInfo(product);

Console.WriteLine($"Expression: {product.WithoutTrivia()}");
Console.WriteLine($"Type: {info.Type}");
Console.WriteLine($"Converted to: {info.ConvertedType}");
```

**Expected output**

```text
Expression: count * 2
Type: int
Converted to: long
```

### Symbols

A symbol is Roslyn's model of a declared named entity, such as a type, method, property, or field. `GetDeclaredSymbol` returns the symbol for a declaration node. `GetMembers` lists the members of a type, including members that the compiler adds. The example filters out compiler-added members and the get and set accessors of the property, then sorts the rest by name.

Requires NuGet package `Microsoft.CodeAnalysis.CSharp` version 5.13.0.

```csharp
using Microsoft.CodeAnalysis;
using Microsoft.CodeAnalysis.CSharp;
using Microsoft.CodeAnalysis.CSharp.Syntax;

string source = """
    public class Counter
    {
        public int Value { get; set; }
        public void Increment() => Value++;
        public static int Create() => 0;
    }
    """;

SyntaxTree tree = CSharpSyntaxTree.ParseText(source);
CSharpCompilation compilation = CSharpCompilation.Create(
    "Demo",
    new[] { tree },
    new[] { MetadataReference.CreateFromFile(typeof(object).Assembly.Location) },
    new CSharpCompilationOptions(OutputKind.DynamicallyLinkedLibrary));
SemanticModel model = compilation.GetSemanticModel(tree);

ClassDeclarationSyntax declaration = tree.GetRoot().DescendantNodes().OfType<ClassDeclarationSyntax>().Single();
INamedTypeSymbol counter = model.GetDeclaredSymbol(declaration)!;

Console.WriteLine($"Type: {counter.ToDisplayString()}");
foreach (ISymbol member in counter.GetMembers()
    .Where(m => !m.IsImplicitlyDeclared && m is not IMethodSymbol { MethodKind: MethodKind.PropertyGet or MethodKind.PropertySet })
    .OrderBy(m => m.Name))
{
    Console.WriteLine($"{member.Kind}: {member.Name}");
}
```

**Expected output**

```text
Type: Counter
Method: Create
Method: Increment
Property: Value
```

### Compilation API

The compilation API compiles code in memory and returns its diagnostics. Each diagnostic has an `Id`, a `Severity`, and a `Location`. The example compiles a method that assigns a string to an `int` and prints the error code and the line where it occurs. `GetLineSpan` returns zero-based line numbers, so the example adds 1.

Requires NuGet package `Microsoft.CodeAnalysis.CSharp` version 5.13.0.

```csharp
using Microsoft.CodeAnalysis;
using Microsoft.CodeAnalysis.CSharp;

string source = """
    class Program
    {
        static void Main()
        {
            int value = "text";
        }
    }
    """;

SyntaxTree tree = CSharpSyntaxTree.ParseText(source);
CSharpCompilation compilation = CSharpCompilation.Create(
    "Demo",
    new[] { tree },
    new[] { MetadataReference.CreateFromFile(typeof(object).Assembly.Location) },
    new CSharpCompilationOptions(OutputKind.ConsoleApplication));

foreach (Diagnostic error in compilation.GetDiagnostics().Where(d => d.Severity == DiagnosticSeverity.Error))
{
    Console.WriteLine($"{error.Id}: line {error.Location.GetLineSpan().StartLinePosition.Line + 1}");
}
```

**Expected output**

```text
CS0029: line 5
```

### Roslyn analyzers

A Roslyn analyzer reads the code and reports diagnostics without changing it. This analyzer reports `==` comparisons with an empty string literal and suggests `string.IsNullOrEmpty`. It registers for one syntax kind, `EqualsExpression`, so Roslyn calls it only for that kind of node. The example runs the analyzer on a compilation with `WithAnalyzers` and prints each diagnostic. Analyzers can also ship as a class library referenced by other projects. The in-process form shown here gives the same diagnostics without a second project. The `#pragma` line turns off rules RS1036, RS1041, and RS2008. The SDK reports them for an analyzer class that lives in an executable and targets .NET 10, and they do not affect the diagnostics this program prints.

Requires NuGet package `Microsoft.CodeAnalysis.CSharp` version 5.13.0.

```csharp
#pragma warning disable RS1036, RS1041, RS2008
using System.Collections.Immutable;
using Microsoft.CodeAnalysis;
using Microsoft.CodeAnalysis.CSharp;
using Microsoft.CodeAnalysis.CSharp.Syntax;
using Microsoft.CodeAnalysis.Diagnostics;

string source = """
    class Program
    {
        static bool IsBlank(string text) => text == "";
        static bool IsSet(string text) => text != "";
    }
    """;

SyntaxTree tree = CSharpSyntaxTree.ParseText(source);
CSharpCompilation compilation = CSharpCompilation.Create(
    "Demo",
    new[] { tree },
    new[] { MetadataReference.CreateFromFile(typeof(object).Assembly.Location) },
    new CSharpCompilationOptions(OutputKind.DynamicallyLinkedLibrary));

var analyzers = ImmutableArray.Create<DiagnosticAnalyzer>(new EmptyStringComparisonAnalyzer());
ImmutableArray<Diagnostic> diagnostics = await compilation.WithAnalyzers(analyzers).GetAnalyzerDiagnosticsAsync();

foreach (Diagnostic diagnostic in diagnostics)
{
    Console.WriteLine($"{diagnostic.Id} at line {diagnostic.Location.GetLineSpan().StartLinePosition.Line + 1}: {diagnostic.GetMessage()}");
}

[DiagnosticAnalyzer(LanguageNames.CSharp)]
public sealed class EmptyStringComparisonAnalyzer : DiagnosticAnalyzer
{
    private static readonly DiagnosticDescriptor Rule = new(
        "CM0001",
        "Compare strings with string.IsNullOrEmpty",
        "Use string.IsNullOrEmpty instead of comparing with \"\"",
        "Style",
        DiagnosticSeverity.Warning,
        isEnabledByDefault: true);

    public override ImmutableArray<DiagnosticDescriptor> SupportedDiagnostics => ImmutableArray.Create(Rule);

    public override void Initialize(AnalysisContext context)
    {
        context.ConfigureGeneratedCodeAnalysis(GeneratedCodeAnalysisFlags.None);
        context.EnableConcurrentExecution();
        context.RegisterSyntaxNodeAction(Analyze, SyntaxKind.EqualsExpression);
    }

    private static void Analyze(SyntaxNodeAnalysisContext context)
    {
        var comparison = (BinaryExpressionSyntax)context.Node;
        if (comparison.Right is LiteralExpressionSyntax literal
            && literal.IsKind(SyntaxKind.StringLiteralExpression)
            && literal.Token.ValueText == "")
        {
            context.ReportDiagnostic(Diagnostic.Create(Rule, comparison.GetLocation()));
        }
    }
}
```

**Expected output**

```text
CM0001 at line 3: Use string.IsNullOrEmpty instead of comparing with ""
```

### Code fixes

A code fix is a `CodeFixProvider` that turns a diagnostic into an edit. The provider names the diagnostic IDs it handles, finds the syntax node under the diagnostic span, and registers a `CodeAction`. Applying the action returns a new document. This example rewrites `text == ""` to `string.IsNullOrEmpty(text)` in an `AdhocWorkspace`, applies the operation, and prints the updated source.

Requires NuGet package `Microsoft.CodeAnalysis.CSharp.Workspaces` version 5.13.0.

```csharp
using System.Collections.Immutable;
using Microsoft.CodeAnalysis;
using Microsoft.CodeAnalysis.CodeActions;
using Microsoft.CodeAnalysis.CodeFixes;
using Microsoft.CodeAnalysis.CSharp;
using Microsoft.CodeAnalysis.CSharp.Syntax;
using Microsoft.CodeAnalysis.Text;

string source = """
    class Program
    {
        static bool IsBlank(string text) => text == "";
    }
    """;

var rule = new DiagnosticDescriptor(
    "CM0001",
    "Compare strings with string.IsNullOrEmpty",
    "Use string.IsNullOrEmpty instead of comparing with \"\"",
    "Style",
    DiagnosticSeverity.Warning,
    isEnabledByDefault: true);

using var workspace = new AdhocWorkspace();
ProjectId projectId = ProjectId.CreateNewId();
DocumentId documentId = DocumentId.CreateNewId(projectId);
Solution solution = workspace.CurrentSolution
    .AddProject(ProjectInfo.Create(
        projectId,
        VersionStamp.Create(),
        "Demo",
        "Demo",
        LanguageNames.CSharp,
        metadataReferences: new[] { MetadataReference.CreateFromFile(typeof(object).Assembly.Location) }))
    .AddDocument(documentId, "Program.cs", SourceText.From(source));
workspace.TryApplyChanges(solution);

Document document = workspace.CurrentSolution.GetDocument(documentId)!;
SyntaxTree tree = (await document.GetSyntaxTreeAsync())!;
BinaryExpressionSyntax comparison = tree.GetRoot().DescendantNodes().OfType<BinaryExpressionSyntax>().Single();
Diagnostic diagnostic = Diagnostic.Create(rule, comparison.GetLocation());

var provider = new EmptyStringComparisonFixProvider();
var actions = new List<CodeAction>();
var context = new CodeFixContext(document, diagnostic, (action, _) => actions.Add(action), CancellationToken.None);
await provider.RegisterCodeFixesAsync(context);

ImmutableArray<CodeActionOperation> operations = await actions.Single().GetOperationsAsync(CancellationToken.None);
foreach (CodeActionOperation operation in operations)
{
    operation.Apply(workspace, CancellationToken.None);
}

Document fixedDocument = workspace.CurrentSolution.GetDocument(documentId)!;
Console.WriteLine(await fixedDocument.GetTextAsync());

public sealed class EmptyStringComparisonFixProvider : CodeFixProvider
{
    public override ImmutableArray<string> FixableDiagnosticIds => ImmutableArray.Create("CM0001");

    public override FixAllProvider GetFixAllProvider() => WellKnownFixAllProviders.BatchFixer;

    public override async Task RegisterCodeFixesAsync(CodeFixContext context)
    {
        SyntaxNode root = (await context.Document.GetSyntaxRootAsync(context.CancellationToken))!;
        BinaryExpressionSyntax comparison = root.FindNode(context.Span).FirstAncestorOrSelf<BinaryExpressionSyntax>()!;

        context.RegisterCodeFix(
            CodeAction.Create(
                "Use string.IsNullOrEmpty",
                ct => ReplaceWithIsNullOrEmpty(context.Document, comparison, ct),
                equivalenceKey: "CM0001"),
            context.Diagnostics);
    }

    private static async Task<Document> ReplaceWithIsNullOrEmpty(
        Document document,
        BinaryExpressionSyntax comparison,
        CancellationToken cancellationToken)
    {
        ExpressionSyntax replacement = SyntaxFactory.ParseExpression(
            $"string.IsNullOrEmpty({comparison.Left.WithoutTrivia()})");
        SyntaxNode root = (await document.GetSyntaxRootAsync(cancellationToken))!;
        SyntaxNode newRoot = root.ReplaceNode(comparison, replacement.WithTriviaFrom(comparison));
        return document.WithSyntaxRoot(newRoot);
    }
}
```

**Expected output**

```text
class Program
{
    static bool IsBlank(string text) => string.IsNullOrEmpty(text);
}
```

### Source generators

A source generator adds source files to a compilation before the compiler binds it. The generated files are compiled with the rest of the code, so other code can refer to the new types. This generator adds a static class in a post-initialization step. The driver runs the generator on the compilation and reports the new syntax tree count, the error count, and whether the generated type exists. The `#pragma` line turns off rules RS1036 and RS1041. The SDK reports them for any generator class in a project that targets .NET 10, and this program runs the generator in-process, so they do not apply.

Requires NuGet package `Microsoft.CodeAnalysis.CSharp` version 5.13.0.

```csharp
#pragma warning disable RS1036, RS1041
using System.Collections.Immutable;
using Microsoft.CodeAnalysis;
using Microsoft.CodeAnalysis.CSharp;

string source = """
    class Program
    {
        static void Main() { }
    }
    """;

SyntaxTree tree = CSharpSyntaxTree.ParseText(source);
CSharpCompilation compilation = CSharpCompilation.Create(
    "Demo",
    new[] { tree },
    new[] { MetadataReference.CreateFromFile(typeof(object).Assembly.Location) },
    new CSharpCompilationOptions(OutputKind.DynamicallyLinkedLibrary));

GeneratorDriver driver = CSharpGeneratorDriver.Create(new GreetingGenerator());
driver = driver.RunGeneratorsAndUpdateCompilation(compilation, out Compilation updated, out ImmutableArray<Diagnostic> _);

Console.WriteLine($"Syntax trees after generation: {updated.SyntaxTrees.Count()}");
Console.WriteLine($"Errors: {updated.GetDiagnostics().Count(d => d.Severity == DiagnosticSeverity.Error)}");
Console.WriteLine($"Generated type found: {updated.GetTypeByMetadataName("Greeting") is not null}");

[Generator]
public sealed class GreetingGenerator : IIncrementalGenerator
{
    public void Initialize(IncrementalGeneratorInitializationContext context)
    {
        context.RegisterPostInitializationOutput(ctx =>
            ctx.AddSource("Greeting.g.cs", "public static class Greeting { public const string Text = \"Hello from a generator\"; }"));
    }
}
```

**Expected output**

```text
Syntax trees after generation: 2
Errors: 0
Generated type found: True
```

### Incremental generators

An incremental generator builds a pipeline from providers. Roslyn caches each value in the pipeline, so when a file changes, only the steps that depend on that file run again. `ForAttributeWithMetadataName` finds every type that has a given attribute, and `RegisterSourceOutput` emits a file for each match. The example marks `Person` with an attribute, runs the generator, and prints the file names and text of the generated sources. The post-initialization step adds the attribute class itself, so it appears as the first generated file. The `#pragma` line turns off rules RS1036 and RS1041 for the same reason as the previous example.

Requires NuGet package `Microsoft.CodeAnalysis.CSharp` version 5.13.0.

```csharp
#pragma warning disable RS1036, RS1041
using Microsoft.CodeAnalysis;
using Microsoft.CodeAnalysis.CSharp;
using Microsoft.CodeAnalysis.CSharp.Syntax;

string source = """
    using AutoToString;

    [AutoToString]
    partial class Person
    {
        public string Name { get; set; } = "";
    }
    """;

SyntaxTree tree = CSharpSyntaxTree.ParseText(source);
CSharpCompilation compilation = CSharpCompilation.Create(
    "Demo",
    new[] { tree },
    new[] { MetadataReference.CreateFromFile(typeof(object).Assembly.Location) },
    new CSharpCompilationOptions(OutputKind.DynamicallyLinkedLibrary));

GeneratorDriver driver = CSharpGeneratorDriver.Create(new AutoToStringGenerator());
driver = driver.RunGenerators(compilation);
GeneratorDriverRunResult result = driver.GetRunResult();

foreach (GeneratedSourceResult generated in result.Results.Single().GeneratedSources)
{
    Console.WriteLine(generated.HintName);
    Console.WriteLine(generated.SourceText);
}

[Generator]
public sealed class AutoToStringGenerator : IIncrementalGenerator
{
    public void Initialize(IncrementalGeneratorInitializationContext context)
    {
        context.RegisterPostInitializationOutput(ctx => ctx.AddSource(
            "AutoToStringAttribute.g.cs",
            "namespace AutoToString { [System.AttributeUsage(System.AttributeTargets.Class)] public sealed class AutoToStringAttribute : System.Attribute { } }"));

        IncrementalValuesProvider<INamedTypeSymbol> classes = context.SyntaxProvider.ForAttributeWithMetadataName(
            "AutoToString.AutoToStringAttribute",
            predicate: static (node, _) => node is ClassDeclarationSyntax,
            transform: static (ctx, _) => (INamedTypeSymbol)ctx.TargetSymbol);

        context.RegisterSourceOutput(classes, static (productionContext, symbol) =>
        {
            string text = $"partial class {symbol.Name}\n{{\n    public static string GeneratedName => \"{symbol.Name}\";\n}}\n";
            productionContext.AddSource($"{symbol.Name}.AutoToString.g.cs", text);
        });
    }
}
```

**Expected output**

```text
AutoToStringAttribute.g.cs
namespace AutoToString { [System.AttributeUsage(System.AttributeTargets.Class)] public sealed class AutoToStringAttribute : System.Attribute { } }
Person.AutoToString.g.cs
partial class Person
{
    public static string GeneratedName => "Person";
}
```

### Custom compiler diagnostics

A diagnostic has a `DiagnosticDescriptor` that holds its ID, title, message format, category, and default severity. `Diagnostic.Create` attaches the descriptor to a location and fills in the message arguments. Tools display the diagnostic in the editor or the build output. This example reports a class whose name does not end with `Service` and prints the diagnostic, its severity, and its message.

Requires NuGet package `Microsoft.CodeAnalysis.CSharp` version 5.13.0.

```csharp
using Microsoft.CodeAnalysis;
using Microsoft.CodeAnalysis.CSharp;
using Microsoft.CodeAnalysis.CSharp.Syntax;

var rule = new DiagnosticDescriptor(
    id: "CM0100",
    title: "Service class name",
    messageFormat: "Type '{0}' must end with 'Service'",
    category: "Naming",
    defaultSeverity: DiagnosticSeverity.Error,
    isEnabledByDefault: true);

SyntaxTree tree = CSharpSyntaxTree.ParseText("class Order { }");
ClassDeclarationSyntax declaration = tree.GetRoot().DescendantNodes().OfType<ClassDeclarationSyntax>().Single();
Diagnostic diagnostic = Diagnostic.Create(rule, declaration.Identifier.GetLocation(), declaration.Identifier.Text);

Console.WriteLine(diagnostic);
Console.WriteLine($"Severity: {diagnostic.Severity}");
Console.WriteLine($"Message: {diagnostic.GetMessage()}");
```

**Expected output**

```text
(1,7): error CM0100: Type 'Order' must end with 'Service'
Severity: Error
Message: Type 'Order' must end with 'Service'
```

### Code transformation

A `CSharpSyntaxRewriter` visits each node in a tree and returns a replacement. Overriding a `Visit` method changes only the nodes of that kind, and the base method keeps the rest of the tree. This example renames the method `Total` to `ComputeTotal` and prints the result with normalized whitespace.

Requires NuGet package `Microsoft.CodeAnalysis.CSharp` version 5.13.0.

```csharp
using Microsoft.CodeAnalysis;
using Microsoft.CodeAnalysis.CSharp;
using Microsoft.CodeAnalysis.CSharp.Syntax;

string source = """
    class Program
    {
        static int Total() => 2 + 3;
    }
    """;

SyntaxNode root = CSharpSyntaxTree.ParseText(source).GetRoot();
SyntaxNode updated = new RenameMethodRewriter("Total", "ComputeTotal").Visit(root)!;

Console.WriteLine(updated.NormalizeWhitespace().ToFullString());

internal sealed class RenameMethodRewriter(string from, string to) : CSharpSyntaxRewriter
{
    public override SyntaxNode? VisitMethodDeclaration(MethodDeclarationSyntax node) =>
        node.Identifier.ValueText == from
            ? node.WithIdentifier(SyntaxFactory.Identifier(to))
            : base.VisitMethodDeclaration(node);
}
```

**Expected output**

```text
class Program
{
    static int ComputeTotal() => 2 + 3;
}
```

### Static code analysis

Static code analysis finds problems in code without running it. The compiler performs some of this work, such as flow analysis that finds unreachable statements and locals that are never read. This example compiles a method with an unused local, an unreachable statement, and a value that is assigned but never read. It then prints the warning IDs and the lines where they occur. Analyzer packages add more checks by using the same APIs.

Requires NuGet package `Microsoft.CodeAnalysis.CSharp` version 5.13.0.

```csharp
using Microsoft.CodeAnalysis;
using Microsoft.CodeAnalysis.CSharp;

string source = """
    class Program
    {
        static int Compute()
        {
            int unused;
            return 1;
            int after = 2;
        }
    }
    """;

SyntaxTree tree = CSharpSyntaxTree.ParseText(source);
CSharpCompilation compilation = CSharpCompilation.Create(
    "Demo",
    new[] { tree },
    new[] { MetadataReference.CreateFromFile(typeof(object).Assembly.Location) },
    new CSharpCompilationOptions(OutputKind.DynamicallyLinkedLibrary));

foreach (Diagnostic warning in compilation.GetDiagnostics()
    .Where(d => d.Severity == DiagnosticSeverity.Warning)
    .OrderBy(d => d.Location.SourceSpan.Start))
{
    Console.WriteLine($"{warning.Id} at line {warning.Location.GetLineSpan().StartLinePosition.Line + 1}");
}
```

**Expected output**

```text
CS0168 at line 5
CS0162 at line 7
CS0219 at line 7
```

### Language specification

The C# language specification defines each feature and the language version that introduced it. Roslyn parses code against a chosen `LanguageVersion`, so it reports a feature that the chosen version does not support. This example compiles a primary constructor, a C# 12 feature, under C# 11 and under C# 12. The compiler rejects the feature in the C# 11 compilation during binding, so the check runs on the compilation and not on the parse alone. Primary constructors need C# 12 (.NET 8).

Requires NuGet package `Microsoft.CodeAnalysis.CSharp` version 5.13.0.

```csharp
using Microsoft.CodeAnalysis;
using Microsoft.CodeAnalysis.CSharp;

string source = """
    public class Point(int x, int y)
    {
        public int X { get; } = x;
        public int Y { get; } = y;
    }
    """;

var references = new[] { MetadataReference.CreateFromFile(typeof(object).Assembly.Location) };
var options = new CSharpCompilationOptions(OutputKind.DynamicallyLinkedLibrary);

SyntaxTree older = CSharpSyntaxTree.ParseText(source, new CSharpParseOptions(LanguageVersion.CSharp11));
CSharpCompilation olderCompilation = CSharpCompilation.Create("Demo", new[] { older }, references, options);
foreach (Diagnostic error in olderCompilation.GetDiagnostics().Where(d => d.Severity == DiagnosticSeverity.Error))
{
    Console.WriteLine($"CSharp11 reports {error.Id}");
}

SyntaxTree current = CSharpSyntaxTree.ParseText(source, new CSharpParseOptions(LanguageVersion.CSharp12));
CSharpCompilation currentCompilation = CSharpCompilation.Create("Demo", new[] { current }, references, options);
Console.WriteLine($"CSharp12 errors: {currentCompilation.GetDiagnostics().Count(d => d.Severity == DiagnosticSeverity.Error)}");
```

**Expected output**

```text
CSharp11 reports CS9058
CSharp12 errors: 0
```

### Compiler optimizations

The compiler changes the emitted CIL when the optimization level changes. `OptimizationLevel.Release` lets the JIT compiler optimize the code and folds constant expressions. `OptimizationLevel.Debug` turns optimization off so that a debugger sees every local. The emitted assembly records this choice in a `DebuggableAttribute`. This example emits the same source under both levels, loads each assembly from memory, and reads the flag that disables optimization.

Requires NuGet package `Microsoft.CodeAnalysis.CSharp` version 5.13.0.

```csharp
using System.Diagnostics;
using System.Reflection;
using Microsoft.CodeAnalysis;
using Microsoft.CodeAnalysis.CSharp;
using Microsoft.CodeAnalysis.Emit;

string source = """
    public static class Calculator
    {
        public static int Answer()
        {
            const int Factor = 6 * 7;
            return Factor;
        }
    }
    """;

Console.WriteLine($"Debug disables optimizations: {DisablesOptimizations(source, OptimizationLevel.Debug)}");
Console.WriteLine($"Release disables optimizations: {DisablesOptimizations(source, OptimizationLevel.Release)}");

static bool DisablesOptimizations(string text, OptimizationLevel level)
{
    SyntaxTree tree = CSharpSyntaxTree.ParseText(text);
    var options = new CSharpCompilationOptions(OutputKind.DynamicallyLinkedLibrary, optimizationLevel: level);
    CSharpCompilation compilation = CSharpCompilation.Create(
        "Demo",
        new[] { tree },
        new[] { MetadataReference.CreateFromFile(typeof(object).Assembly.Location) },
        options);

    using var stream = new MemoryStream();
    EmitResult result = compilation.Emit(stream);
    Assembly assembly = Assembly.Load(stream.ToArray());
    var attribute = assembly.GetCustomAttribute<DebuggableAttribute>();
    return attribute is not null && (attribute.DebuggingFlags & DebuggableAttribute.DebuggingModes.DisableOptimizations) != 0;
}
```

**Expected output**

```text
Debug disables optimizations: True
Release disables optimizations: False
```

## Common pitfalls

- Comparing `SyntaxNode.ToString()` output to expected text. The string includes trivia, so a node with a leading space does not match the same text without one. Compare with `WithoutTrivia()`, `NormalizeWhitespace()`, or the node kind instead.
- Passing a syntax tree to a semantic model from a different compilation. Roslyn throws an `ArgumentException` because the tree is not part of that compilation. Get the model from the same `CSharpCompilation` that owns the tree.
- Omitting metadata references. Code that uses `string` or `Console` then fails with `CS0246`, the error for a type or namespace that the compiler cannot find. Add a reference for each assembly the code uses.
- Reading `GetLineSpan` as one-based. `StartLinePosition.Line` counts from zero, so a diagnostic on the first line reports 0. Add 1 when printing a line number for people.
- Registering an analyzer for every syntax kind. The analyzer runs on every node in every file, which slows the build. Register for the one `SyntaxKind` that the rule needs.
- Reporting diagnostics in generated code. The build shows warnings that the developer cannot fix in place. Call `ConfigureGeneratedCodeAnalysis` with `GeneratedCodeAnalysisFlags.None` to skip generated files.
- Writing a code fix that edits the whole document for one diagnostic. The fix changes unrelated lines and conflicts with other fixes. Replace only the node under `context.Span`, and return the same `equivalenceKey` for every fix that does the same work.
- Using `ISourceGenerator` in new code. The older interface has no pipeline caching, so every keystroke reruns the generator on the whole compilation. Implement `IIncrementalGenerator` and pass only equatable models through the pipeline.
- Putting `ISymbol` values into a generator pipeline. Symbols do not compare by value, so the cache never matches and the generator reruns each time. Transform each symbol into a record with string and primitive fields before the output step.
- Returning `null` from a `CSharpSyntaxRewriter` visit method. Roslyn removes the node from the tree, so later code that looks for that node finds nothing. Return the node itself, or call `base` for the default behavior, when the node should stay.

## Mastery challenge

Develop a Roslyn analyzer that detects a custom coding anti-pattern and provides an automated fix.
