# 163 Cumulative Array Sum

Create a function that takes an array of numbers and returns an array where each number is the sum of itself + all previous numbers in the array.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/163%20Cumulative%20Array%20Sum.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/163%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program163`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program163
{
    public static double[] CumulativeSum(double[] arr)
    {
        if (arr.Length == 0)
        {
            return new double[0];
        }

        double[] cumulative = new double[arr.Length];
        cumulative[0] = arr[0];

        for (int i = 1; i < arr.Length; i++)
        {
            cumulative[i] = cumulative[i - 1] + arr[i];
        }

        return cumulative;
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests163"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(new double[] { }, new double[] { })]
[TestCase(new double[] { 1 }, new double[] { 1 })]
[TestCase(new double[] { 1, 2, 3 }, new double[] { 1, 3, 6 })]
[TestCase(new double[] { -1, -2, -3 }, new double[] { -1, -3, -6 })]
[TestCase(new double[] { 1, -2, 3 }, new double[] { 1, -1, 2 })]
[TestCase(new double[] { 3, 3, -2, 408, 3, 3, 0, 66, 2, -2, 2, 3, 4, 2, -47, 3, 3, 2 }, new double[] { 3, 6, 4, 412, 415, 418, 418, 484, 486, 484, 486, 489, 493, 495, 448, 451, 454, 456 })]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
