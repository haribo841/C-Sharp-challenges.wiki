# Getting started

[Home](Home) | [Getting started](Getting-Started) | [Project map](Project-Map) | [Sources and reuse](Sources-and-Reuse)

## Prerequisites

The source retains its historical .NET 7 target. Use the SDK/runtime requirements and warnings documented in the repository; a framework migration is a separate task.

## First useful path

1. Restore the solution.
2. Run the complete NUnit test project in Release.
3. Use the existing exercise catalog for source/test pairs. Launch benchmarks separately from unit tests.

Run from the cloned repository root unless a command changes directory:

~~~powershell
dotnet restore edabit.sln
dotnet test Tests/Tests.csproj --configuration Release
~~~

[Read the complete source README](https://github.com/haribo841/C-Sharp-challenges/blob/906d223c390cd05a7849373abe52a7204aba79fb/README.md) before changing versions, configuration or input data.

## Before running anything

This is an educational source collection, not an installed application or distributed library. Exercises retained as 167-173 and their matching tests must not disappear during renumbering.
