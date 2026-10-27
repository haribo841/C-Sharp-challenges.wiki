# 074 Amazing Edabit

Create a function that takes a string and changes the word amazing to not amazing. Return the string without any change if the word edabit is part of the string.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/074%20Amazing%20Edabit.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/074%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program74`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program74
{
    public static string AmazingEdabit(string str) => str.Contains("edabit") ? str : str.Replace("amazing", "not amazing");
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests74"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase("edabit is amazing.", "edabit is amazing.")]
[TestCase("Mubashir is amazing.", "Mubashir is not amazing.")]
[TestCase("Trump is amazing.", "Trump is not amazing.")]
[TestCase("Infinity is amazing.", "Infinity is not amazing.")]
[TestCase("Mubashir and edabit are amazing.", "Mubashir and edabit are amazing.")]
[TestCase("Matt is amazing.", "Matt is not amazing.")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
