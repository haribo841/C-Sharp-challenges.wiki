# 091 Yen to USD

Create a function that can turn JPY (Japanese yen) to USD (American dollar).

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/091%20Yen%20to%20USD.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/091%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program91`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program91
{
    public static double YenToUsd(int yen) => (double)(int)(yen / 107.5 * 100 + 0.5) / 100;
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests91"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(1, 0.01)]
[TestCase(500, 4.65)]
[TestCase(649, 6.04)]
[TestCase(1000, 9.3)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
