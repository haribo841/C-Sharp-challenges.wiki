# 087 The Study of Wumbology

Create a function that flips M's to W's (all uppercase).

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/087%20The%20Study%20of%20Wumbology.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/087%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program87`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program87
{
    public static string Wumbo(string words) => words.Replace('M', 'W');
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests87"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase("WHAT DO YOU MEAN WE'RE OUT OF MONEY", "WHAT DO YOU WEAN WE'RE OUT OF WONEY")]
[TestCase("ABCDEFGHIJKLMNOPQRSTUVWXYZ", "ABCDEFGHIJKLWNOPQRSTUVWXYZ")]
[TestCase("1 WUMBO 2 WUMBO 3 WUMBO 4", "1 WUWBO 2 WUWBO 3 WUWBO 4")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
