# 093 Number to Dashes

Create a function that takes a number (from 1 - 60) and returns a corresponding string of hyphens.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/093%20Number%20to%20Dashes.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/093%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program93`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program93
{
    public static string Go(int num) => new('-', num);
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests93"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(1, "-")]
[TestCase(2, "--")]
[TestCase(3, "---")]
[TestCase(4, "----")]
[TestCase(5, "-----")]
[TestCase(6, "------")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
