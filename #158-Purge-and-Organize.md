# 158 Purge and Organize

Given an array of numbers, write a function that returns an array that... Has all duplicate elements removed. Is sorted from least value to greatest value.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/158%20Purge%20and%20Organize.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/158%20Test.cs) | [Catalog](Home)

## Approach

Remove duplicate numeric values and sort the remaining values directly. Avoid converting numbers into comma-separated text, so decimal separators and substring matches cannot corrupt the result.

## Current implementation

The excerpt below is from `Program158`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program158
{
    public static double[] UniqueSort(double[] arr)
    {
        return arr.Distinct().OrderBy(number => number).ToArray();
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests158"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(new double[] { 1, 5, 8, 2, 3, 4, 4, 4, 10 }, new double[] { 1, 2, 3, 4, 5, 8, 10 })]
[TestCase(new double[] { 1, 2, 5, 4, 7, 7, 7 }, new double[] { 1, 2, 4, 5, 7 })]
[TestCase(new double[] { 7, 6, 5, 4, 3, 2, 1, 0, 1 }, new double[] { 0, 1, 2, 3, 4, 5, 6, 7 })]
[TestCase(new double[] { 3, 6, 5, 4, 3, 27, 1, 100, 1 }, new double[] { 1, 3, 4, 5, 6, 27, 100 })]
[TestCase(new double[] { -9, -3.1414, -87, 8, -4.323827, -3.1415, -3.1415 }, new double[] { -87, -9, -4.323827, -3.1415, -3.1414, 8 })]
[TestCase(new double[] { }, new double[] { })]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
