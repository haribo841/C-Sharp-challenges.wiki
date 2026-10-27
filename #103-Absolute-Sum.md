# 103 Absolute Sum

Take an array of integers (positive or negative or both) and return the sum of the absolute value of each element.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/103%20Absolute%20Sum.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/103%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program103`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program103
{
    public static int GetAbsSum(int[] arr)
    {
        int y = 0;
        for (int i = 0; i < arr.Length; i++)
        {
            y += Math.Abs(arr[i]);
        }
        return y;
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests103"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(new int[] { 2, -1, -3, 4, 8 }, 18)]
[TestCase(new int[] { -1 }, 1)]
[TestCase(new int[] { -1, -3, -5, -4, -10, 0 }, 23)]
[TestCase(new int[] { 8, 9, 10, 32, 101, -10 }, 170)]
[TestCase(new int[] { 500 }, 500)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
