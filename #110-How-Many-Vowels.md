# 110 How Many Vowels

Create a function that takes a string and returns the number (count) of vowels contained within it.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/110%20How%20Many%20Vowels.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/110%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program110`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program110
{
    public static int CountVowels(string str)
    {
        string vowels = "aeiou";
        return str.Count(c => vowels.Contains(c));
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests110"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase("Celebration", 5)]
[TestCase("Palm", 1)]
[TestCase("Prediction", 4)]
[TestCase("Suite", 3)]
[TestCase("Quote", 3)]
[TestCase("Portrait", 3)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
