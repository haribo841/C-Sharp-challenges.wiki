# 083 No Conditionals

Write a function that returns 0 if the input is 1, and returns 1 if the input is 0.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/083%20No%20Conditionals.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/083%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program83`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program83
{
    public static int Flip(int y) => 1 - y;
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests83"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(0, 1)]
[TestCase(1, 0)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
