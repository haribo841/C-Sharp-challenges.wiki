# 148 Among Us Imposter Formula

Create a function that calculates the chance of being an imposter. The formula for the chances of being an imposter is 100 � (i / p) where i is the imposter count and p is the player count. Make sure to round the value to the nearest integer and return the value as a percentage.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/148%20Among%20Us%20Imposter%20Formula.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/148%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program148`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program148
{
    public static string ImposterFormula(int i, int p) => $"{Math.Round(100 * ((double)i / p))}%";
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests148"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(1, 9, "11%")]
[TestCase(2, 10, "20%")]
[TestCase(3, 7, "43%")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
