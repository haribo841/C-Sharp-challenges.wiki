# 072 String Ending Matches

Create a function that takes two strings and returns true if the first string ends with the second string; otherwise return false.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/072%20String%20Ending%20Matches.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/072%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program72`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program72
{
    public static bool CheckEnding(string str1, string str2) => str1.EndsWith(str2);
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests72"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase("abc", "bc", true)]
[TestCase("abc", "d", false)]
[TestCase("samurai", "zi", false)]
[TestCase("feminine", "nine", true)]
[TestCase("convention", "tio", false)]
[TestCase("cooperative", "ooper", false)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
