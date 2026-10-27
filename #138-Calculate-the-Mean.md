# 138 Calculate the Mean

Create a function that takes an array of numbers and returns the mean (average) of all those numbers.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/138%20Calculate%20the%20Mean.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/138%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program138`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program138
{
    public static double Mean(int[] arr) => Math.Round(arr.Average(), 2);
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests138"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(new int[] { 1, 0, 4, 5, 2, 4, 1, 2, 3, 3, 3 }, 2.55)]
[TestCase(new int[] { 324, 543, 654, 9876 }, 2849.25)]
[TestCase(new int[] { 0, 0, 0, 0 }, 0.0)]
[TestCase(new int[] { 30, 40, 20, 100, 30 }, 44.0)]
[TestCase(new int[] { 1, 1, 1, 0 }, 0.75)]
[TestCase(new int[] { 1, 1, 0, 1, 2, 1, 1, 1, 0, 0 }, 0.8)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
