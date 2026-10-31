# Project map and checks

[Home](Home) | [Getting started](Getting-Started) | [Project map](Project-Map) | [Sources and reuse](Sources-and-Reuse)

## Source layout

The following entries were present in the inspected source snapshot. Build caches, generated output and personal/private archive names are not advertised as product components.

| Location | Entry type |
| --- | --- |
| [.DS_Store](https://github.com/haribo841/C-Sharp-challenges/blob/906d223c390cd05a7849373abe52a7204aba79fb/.DS_Store) | Versioned file |
| [.editorconfig](https://github.com/haribo841/C-Sharp-challenges/blob/906d223c390cd05a7849373abe52a7204aba79fb/.editorconfig) | Versioned file |
| [.gitignore](https://github.com/haribo841/C-Sharp-challenges/blob/906d223c390cd05a7849373abe52a7204aba79fb/.gitignore) | Versioned file |
| [Challenges](https://github.com/haribo841/C-Sharp-challenges/tree/906d223c390cd05a7849373abe52a7204aba79fb/Challenges) | Directory |
| [LICENSE](https://github.com/haribo841/C-Sharp-challenges/blob/906d223c390cd05a7849373abe52a7204aba79fb/LICENSE) | Versioned file |
| [README.md](https://github.com/haribo841/C-Sharp-challenges/blob/906d223c390cd05a7849373abe52a7204aba79fb/README.md) | Versioned file |
| [Tests](https://github.com/haribo841/C-Sharp-challenges/tree/906d223c390cd05a7849373abe52a7204aba79fb/Tests) | Directory |
| [docs](https://github.com/haribo841/C-Sharp-challenges/tree/906d223c390cd05a7849373abe52a7204aba79fb/docs) | Directory |
| [edabit.sln](https://github.com/haribo841/C-Sharp-challenges/blob/906d223c390cd05a7849373abe52a7204aba79fb/edabit.sln) | Versioned file |

## Checks and evidence

NUnit covers the numbered exercises. BenchmarkDotNet runs selected scenarios and is not a substitute for the unit-test suite. Existing historical timing notes in the wiki are not fresh benchmark measurements.

The repository documents these check commands:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release
~~~

This wiki publication verifies documentation structure and references. It does not rerun the entire application or claim that old source, installer packages, external datasets, model weights or credentials were validated.

## Boundaries

This is an educational source collection, not an installed application or distributed library. Exercises retained as 167-173 and their matching tests must not disappear during renumbering.
