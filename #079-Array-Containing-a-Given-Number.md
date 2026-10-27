# 079 Array Containing a Given Number

Write a method to check if an array contains a particular number.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/079%20Array%20Containing%20a%20Given%20Number.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/079%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program79`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program79
{
    public static bool Check(int[] arr, int el)
    {
        HashSet<int> hashSet = new(arr);
        return hashSet.Contains(el);
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests79"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(new int[] { 1, 2, 3, 4, 5 }, 3, true)]
[TestCase(new int[] { 1, 1, 2, 1, 1 }, 3, false)]
[TestCase(new int[] { 1, 1, 2, 1, 5, 4, 7 }, 7, true)]
[TestCase(new int[] { 1, 1, 2, 1, 5, 4, 7 }, 8, false)]
[TestCase(new int[] { 5, 5, 5, 6 }, 5, true)]
[TestCase(new int[0], 5, false)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
