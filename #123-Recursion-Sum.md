# 123 Recursion Sum

Write a function that recursively finds the sum of the first n natural numbers.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/123%20Recursion%20Sum.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/123%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program123`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public class Program123
{
    public static int Sum(int n) => n == 0 ? 0 : n + Sum(--n);// => n == 0 ? 0 : n + Sum(n - 1);
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests123"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(1, 1)]
[TestCase(5, 15)]
[TestCase(7, 28)]
[TestCase(10, 55)]
[TestCase(12, 78)]
[TestCase(15, 120)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
