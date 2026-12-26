# Review: C# Mastery site

Verdict: CHANGES_REQUESTED (3 blocking findings, listed in review.json).

## Evidence checked

- Read the spec, the plan, and `git log -n 8`. The latest commit is b010075. Build and compile checks were not rerun.
- Structure: 24 files under `docs/`. Each of the 20 topic pages has H1, then H2 Concept, Syntax, Use cases, Common pitfalls, Mastery challenge, in that order, and no other H2. The fence-aware heading scan matched the plan's section 4 outline for all 20 pages, in order, with these H3 counts: 24, 20, 18, 20, 15, 15, 21, 22, 17, 24, 19, 16, 17, 33, 27, 22, 21, 23, 28, 24.
- Mastery challenge: the text under each page's Mastery challenge H2 matches the spec sentence for all 20 topics.
- Nav: `mkdocs.yml` `nav:` matches plan section 2, with all 20 topic pages, Home, Learning Path, Projects, and References.
- Home: five priority areas and the spec core message. Learning path: the 12-phase table, each phase linked, and the suggested-order note. Projects: 10-project table; each of the 10 projects has the five quality bullets with concrete deliverables. References: six spec links. All six links returned HTTP 200.
- Pinned NuGet versions in requirement lines: all 17 exist on nuget.org.
- Text checks: no placeholder words (TODO, TBD, lorem, coming soon, placeholder), no em dashes, no banned words, no `IL`/`MSIL` abbreviation (case-sensitive search). Case-insensitive hits were substrings of other words, such as `IsNullOrEmpty`.
- Every `csharp` use case on topics 02 to 12, 14, 15, 17 to 20 has a Requires line where a package, project, or setting is needed. Topic 13 does not (finding F3).
- Read in full: home, learning path, references, projects. Read the first two use cases and the pitfalls section of every topic page, plus spot checks of topic 02 (records, structs, equality), topic 03 (C# 14 extension block with its version note), topic 13 (analyzer), topic 16 (Migrations), and topic 18 (Concept, Python mapping). Output blocks checked by hand against the code they follow. No mismatch found in the sections read.
- Prior review fixes, confirmed: the "C# Programming Concepts" link now resolves. The projects page has one H2, "Coverage for each project". Topic 05 has the H3 "IEnumerable vs. IQueryable". Topic 05 pins Sqlite 10.0.7. Topics 11 and 12 use CIL wording.

## Blocking findings

- F1: `docs/topics/01-csharp-fundamentals.md`, H3 `.NET SDK` and H3 `.NET CLI`. Each use case has only a PowerShell block. Plan section 3 and the brief require a runnable C# example in every use case.
- F2: `docs/topics/16-entity-framework-core-database-engineering.md`, H3 `Migrations`. The use case has only a PowerShell block and no C# example.
- F3: `docs/topics/13-roslyn-compiler-development.md`, 12 use cases. Each C# block uses Microsoft.CodeAnalysis but has no `Requires NuGet package` line directly above it. Plan section 5 requires that line. The Requires line under `Compiler architecture` does not cover these blocks, because plan section 5 requires each example to stand alone.

## Non-blocking notes (not findings)

- `docs/topics/17-distributed-systems.md`, H3 `Service-oriented architecture`: the example has `using System.Collections.Generic;`, which plan section 5 excludes because it is an implicit using.
- Glossary: `callback` appears in `docs/topics/07-multithreading.md` (H3 `ThreadPool`) and in the H3-less concept paragraph of `docs/topics/08-async-await-internals.md` (H3 `Asynchronous programming models`). The plan says to avoid this word for event handlers. These uses describe the APIs, so they are style only.
- `docs/projects.md`: "threat modeling" is named only for project 6. The spec asks for "threat modeling and safeguards" for each project. Each project has safeguards, so the plan's rule is met.
- Roslyn examples run in-process as console programs, not as class library projects (plan section 5). The earlier review recorded this as non-blocking, and it is not reopened here.
