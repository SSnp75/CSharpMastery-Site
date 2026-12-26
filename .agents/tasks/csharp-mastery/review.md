# C# Mastery Site: Review

Verdict: CHANGES_REQUESTED. One blocking finding: a broken Microsoft reference on the References page.

## Evidence checked

- Git log (8 commits): recorded strict build, page, nav, compile, and text checks. Not rerun.
- Files: all 24 pages exist under `docs/`. `mkdocs.yml` nav lists the 20 topic pages, Home, Learning Path, Projects, and References, in the plan's order and labels.
- Headings: each topic page has H1, then H2 Concept, Syntax, Use cases, Common pitfalls, Mastery challenge in order. The only other H2 or H1 text (pages 18 and 20) sits inside `text` fences. Every H3 matches the plan outline in order on all 20 pages, except the wording note below.
- Mastery challenges: all 20 match the spec text verbatim.
- Use cases: every H3 has one non-text fence (or a `text` fence for grammar or non-C# output) followed by `**Expected output**` and a `text` block. Checked the code and output of about 40 use cases by reading them (first and middle use case on each page). Traced outputs for LINQ lazy evaluation, function composition, semaphore counts, rolling-update math, the dead-letter simulation, and the sharding example. They match the code.
- Requirement lines: present for NuGet, project-setting, template, Docker, and cloud examples. The BenchmarkDotNet, Docker, Terraform, and load-test blocks carry `Output is not diffed`.
- Spec topic bullets: each of the 20 topic lists maps to the page outline, with no item dropped.
- Writing rules: no TODO, TBD, coming soon, placeholder, or em or en dashes. The `lorem` hits are `IsNullOrEmpty` matches.
- Home: five priority areas and the core message. Learning path: the 12-phase table with links and the suggested-order note. Projects: all 10 projects, each with Correctness, Performance, Maintainability, Security, and Production readiness bullets. References: six spec links.
- Link check (this review, HTTP GET): five of six Microsoft links return 200. `https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/` returns 404 (References, line 6).

## Blocking finding

1. `docs/references.md`, line 6. The "C# Programming Concepts" link points to a URL that returns 404. Fix: point it to `https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/`, which returns 200 with the title "C# Programming Concepts". The plan (assumption 8) names that URL.

## Non-blocking notes

- `docs/projects.md`: the plan calls for one H2 "Coverage for each project". The page uses one H2 per project instead. Every project still has the five quality areas and concrete deliverables.
- `docs/topics/05-linq-mastery.md`, line 284: the H3 is "`IEnumerable<T>` vs. `IQueryable<T>`". The outline reads "IEnumerable vs. IQueryable".
- Glossary: `docs/topics/11-clr-runtime-internals.md` lines 53, 64, and 555 and `docs/topics/12-reflection-metaprogramming.md` line 527 use "IL" in prose and labels. The glossary prefers "CIL".
- Convention: the analyzer and code-fix examples in `docs/topics/13-roslyn-compiler-development.md` (Roslyn analyzers, Code fixes) run as console programs with a "Requires NuGet package" line. Plan section 5 specifies a class library and a different requirement-line form.
- Version pinning: `docs/topics/05-linq-mastery.md` line 450 pins `Microsoft.EntityFrameworkCore.Sqlite` 10.0.16. Topic 16 pins 10.0.7.

## Not run

No build, test, or compile step was rerun, as the step required. The recorded evidence covers the examples.
