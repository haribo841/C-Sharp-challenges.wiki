# 137 Average of All Elements a Whole Number

Create a function that takes an array as an argument and returns true or false depending on whether the average of all elements in the array is a whole number or not.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/137%20Average%20of%20All%20Elements%20a%20Whole%20Number.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/137%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program137`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program137
{
    public static bool IsAvgWhole(int[] arr) => arr.Sum() % arr.Length == 0;
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests137"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(new int[] { 3, 5, 9 }, false)]
[TestCase(new int[] { 1, 1, 1, 1 }, true)]
[TestCase(new int[] { 1, 2, 3, 4, 5 }, true)]
[TestCase(new int[] { 5, 2, 4 }, false)]
[TestCase(new int[] { 11, 22 }, false)]
[TestCase(new int[] { 4, 1, 7, 9, 2, 5, 7, 2, 4 }, false)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
