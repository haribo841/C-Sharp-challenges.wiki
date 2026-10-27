# 081 Reverse an Array

Write a function to reverse an array.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/081%20Reverse%20an%20Array.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/081%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program81`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program81
{
    public static int[] Reverse(int[] arr)
    {
        Array.Reverse(arr);
        return arr;
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests81"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(new int[] { 1, 2, 3, 4 }, new int[] { 4, 3, 2, 1 })]
[TestCase(new int[] { 5, 6, 7 }, new int[] { 7, 6, 5 })]
[TestCase(new int[] { 9, 9, 2, 3, 4 }, new int[] { 4, 3, 2, 9, 9 })]
[TestCase(new int[] { 3, 3 }, new[] { 3, 3 })]
[TestCase(new int[] { -1, -1, -1 }, new int[] { -1, -1, -1 })]
[TestCase(new int[] { }, new int[] { })]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
