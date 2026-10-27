# 120 Remove the First and Last Characters

Create a function that removes the first and last characters from a string.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/120%20Remove%20the%20First%20and%20Last%20Characters.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/120%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program120`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program120
{
    public static string RemoveFirstLast(string str) => str.Length > 2 ? str[1..^1] : str;
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests120"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase("hello", "ell")]
[TestCase("benefit", "enefi")]
[TestCase("wordy", "ord")]
[TestCase("maybe", "ayb")]
[TestCase("to", "to")]
[TestCase("a", "a")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
